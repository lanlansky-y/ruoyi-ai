# RuoYi AI 系统调用各大模型的详细过程

本文档基于源码分析，说明 RuoYi AI 从接收用户请求到调用各类大模型（OpenAI、DIFY、扣子、智谱、通义千问、DeepSeek、Ollama、FastGPT、RagFlow、图片识别等）的完整流程。

---

## 一、整体调用链路概览

```
用户/前端
    │
    ▼  POST /chat/send  (ChatRequest: model, messages, kid, autoSelectModel, hasAttachment, ...)
ChatController.sseChat()
    │
    ▼
SseServiceImpl.sseChat()
    │  ├─ 记录 token、构建消息列表 buildChatMessageList()（含知识库 RAG 与系统提示词）
    │  ├─ 可选：创建会话、保存用户消息
    │  ├─ 模型选择：autoSelectModelAndGetService(chatRequest)
    │  │     ├─ hasAttachment==true → 按 category="image" 选最高优先级模型
    │  │     ├─ autoSelectModel==true → 按 category="chat" 选最高优先级模型
    │  │     └─ 否则 → 按 chatRequest.getModel() 查库得到 ChatModelVo
    │  ├─ 可选：ChatRetryHelper 重试/降级（仅当 autoSelectModel 时）
    │  └─ 得到 IChatService
    │
    ▼
ChatServiceFactory.getChatService(category)
    │  返回 BillingChatServiceProxy(原始 IChatService, chatCostService)
    │  （余额校验 → 包装 SseEmitter 收集 AI 回复 → 调用真实服务）
    │
    ▼
BillingChatServiceProxy.chat(chatRequest, emitter)
    │  ├─ 检查余额 chatCostService.checkBalanceSufficient(chatRequest)
    │  ├─ 使用 BillingSseEmitter 包装，在 complete 时：保存 AI 消息 + 计费
    │  └─ delegate.chat(chatRequest, billingEmitter)
    │
    ▼
具体 *ServiceImpl.chat(chatRequest, emitter)
    │  根据 category 对应实现：OpenAIServiceImpl / DifyServiceImpl / CozeServiceImpl / ...
    │  各实现内部：chatModelService.selectModelByName(chatRequest.getModel()) 取配置
    │  使用 ChatModelVo（apiHost、apiKey、modelName 等）创建对应 SDK/Client，发起流式请求
    │  将模型返回的 token 通过 emitter.send() 推给前端，最后 emitter.complete()
    │
    ▼
外部大模型 API（OpenAI 兼容 / DIFY / 扣子 / 智谱 / 通义 / DeepSeek / Ollama / FastGPT / RagFlow / 多模态等）
```

**工作流场景**（如 AI 流程编排中的 LLM 节点）不经过 BillingChatServiceProxy，直接使用 `ChatServiceFactory.getOriginalService(category)` 获取原始 `IChatService`，并调用其 `chat(ChatRequest, StreamingChatResponseHandler)`（若实现支持），由工作流模块单独处理计费与状态。

---

## 二、模型配置与选择

### 2.1 模型配置来源（数据库）

- **表**：`chat_model`（通过 `ChatModel` 实体、`ChatModelVo` 视图对象访问）。
- **查询服务**：`IChatModelService` / `ChatModelServiceImpl`（位于 `ruoyi-modules-api/ruoyi-chat-api`）。

常用方法：

| 方法 | 说明 |
|------|------|
| `selectModelByName(String modelName)` | 按“模型名称”查一条配置，各实现类用此取 apiHost、apiKey、modelName |
| `selectModelByCategoryWithHighestPriority(String category)` | 按分类查优先级最高的一条（用于“自动选模型”） |
| `selectFallbackModelByCategoryAndLessPriority(category, currentPriority)` | 同分类下优先级低于当前模型的降级模型，用于重试失败后降级 |

**ChatModelVo 中与调用强相关的字段**：

- `category`：模型分类，对应 `ChatModeType`，决定使用哪个 `IChatService` 实现。
- `modelName`：模型名称（如 gpt-4、qwen-turbo、deepseek-chat），请求时传给上游。
- `apiHost`：请求地址（如 OpenAI 兼容 base URL、DIFY 控制台地址、扣子 API 地址等）。
- `apiKey`：密钥。
- `priority`：优先级，用于自动选择与降级（值越大优先级越高）。
- 其他：`modelPrice`、`systemPrompt`、`remark` 等用于计费、默认系统提示词、RagFlow 的 chat_id 等。

### 2.2 模型分类与实现类映射（category → IChatService）

| category（ChatModeType） | 实现类 | 说明 |
|--------------------------|--------|------|
| `chat` | OpenAIServiceImpl | OpenAI 兼容接口（含中转）、可选 MCP 工具前置调用 |
| `ollama` | OllamaServiceImpl | 本地 Ollama |
| `dify` | DifyServiceImpl | DIFY 平台 |
| `coze` | CozeServiceImpl | 扣子（Coze）|
| `zhipu` | ZhipuAiChatServiceImpl | 智谱清言 |
| `deepseek` | DeepSeekChatImpl | DeepSeek（含深度思考模式）|
| `qianwen` | QianWenAiChatServiceImpl | 通义千问 |
| `image` | ImageServiceImpl | 图片识别（多模态）|
| `fastgpt` | FastGPTServiceImpl | FastGPT |
| `ragflow` | RagFlowServiceImpl | RagFlow（OpenAI 兼容 + 固定 chat_id 路径）|
| `vector` | （知识库用）| 用于 Embedding/向量，不作为对话主模型在此路由 |

工厂在启动时通过 `ApplicationContext.getBeansOfType(IChatService.class)` 收集所有实现，并以 `getCategory()` 为 key 放入 Map；`getChatService(category)` 返回带计费代理的实例，`getOriginalService(category)` 返回未包装实例（工作流用）。

---

## 三、各模型调用详细过程

以下按“分类 → 配置获取 → 客户端构建 → 请求构建 → 发起调用 → 流式回写”的顺序说明。

### 3.1 OpenAI 兼容（chat）— OpenAIServiceImpl

- **配置**：`chatModelVo = chatModelService.selectModelByName(chatRequest.getModel())`，使用 `apiHost`、`apiKey`。
- **客户端**：`ChatConfig.createOpenAiStreamClient(chatModelVo.getApiHost(), chatModelVo.getApiKey())`，内部使用项目封装的 `OpenAiStreamClient`（OkHttp + OpenAI 兼容流式接口）。
- **可选 MCP**：若 `spring.ai.mcp.client.enabled=true`，会先用 Spring AI 的 `ChatClient` 做一次 `mcpChat(prompt)`，把“工具返回信息”拼成一条 USER 消息加入 `messages`。
- **请求**：`ChatCompletion.builder().messages(messages).model(chatRequest.getModel()).stream(true).build()`。
- **调用**：`openAiStreamClient.streamChatCompletion(completion, listener)`，listener 由 `ChatServiceHelper.createOpenAiListener(emitter, chatRequest)` 提供，将 SSE 解析出的内容通过 `emitter.send()` 推给前端，结束时 `emitter.complete()`。
- **工作流**：未实现 `chat(ChatRequest, StreamingChatResponseHandler)`，工作流如需 OpenAI 兼容一般走其他已支持 handler 的实现（如 DeepSeek/千问/Ollama）或自行扩展。

### 3.2 DIFY — DifyServiceImpl

- **配置**：`chatModelVo = chatModelService.selectModelByName(chatRequest.getModel())`，使用 `apiHost`、`apiKey`。
- **客户端**：`DifyConfig.builder().baseUrl(apiHost).apiKey(apiKey).connectTimeout/readTimeout/writeTimeout(...).build()`，`DifyClientFactory.createClient(config)`（dify-java-client）。
- **请求**：`ChatMessage.builder().query(chatRequest.getPrompt()).user(chatRequest.getUserId().toString()).responseMode(ResponseMode.STREAMING).build()`；若有会话则从 `chatSessionService.queryById(sessionId)` 取 `conversationId` 并 set 到 message，实现多轮。
- **调用**：`chatClient.sendChatMessageStream(message, ChatStreamCallback)`，在 `onMessage` 中 `emitter.send(event.getAnswer())`，在 `onMessageEnd` 中 `emitter.complete()` 并可选更新会话的 conversationId；错误通过 `ChatServiceHelper.onStreamError` 回写。

### 3.3 扣子（Coze）— CozeServiceImpl

- **配置**：同上，`selectModelByName`，使用 `apiHost`、`apiKey`；扣子场景下 `modelName` 常作为 Bot ID 使用。
- **客户端**：`TokenAuth(apiKey)` + `CozeAPI.Builder().baseURL(apiHost).auth(auth).readTimeout(10000).build()`（coze-api 官方 SDK）。
- **请求**：`CreateChatReq.builder().botID(chatModelVo.getModelName()).userID(chatRequest.getUserId().toString()).messages(Collections.singletonList(Message.buildUserQuestionText(chatRequest.getPrompt()))).build()`。
- **调用**：`coze.chat().stream(req)` 得到 `Flowable<ChatEvent>`，在独立线程中 `blockingForEach`：`CONVERSATION_MESSAGE_DELTA` 时 `emitter.send(event.getMessage().getContent())`，`CONVERSATION_CHAT_COMPLETED` 时 `emitter.complete()`；异常时 `ChatServiceHelper.onStreamError`。

### 3.4 智谱（Zhipu）— ZhipuAiChatServiceImpl

- **配置**：`selectModelByName`，使用 `modelName`、`apiKey`。
- **客户端**：Langchain4j `ZhipuAiStreamingChatModel.builder().model(chatModelVo.getModelName()).apiKey(chatModelVo.getApiKey()).logRequests/logResponses(true).build()`。
- **请求/调用**：`model.chat(chatRequest.getPrompt(), StreamingChatResponseHandler)`，handler 内 `onPartialResponse` → `emitter.send(token)`，`onCompleteResponse` → `emitter.complete()`，`onError` → `ChatServiceHelper.onStreamError`。当前对话仅使用 prompt，未把历史 messages 转成 Langchain4j 多轮格式。

### 3.5 通义千问（QianWen）— QianWenAiChatServiceImpl

- **配置**：`selectModelByName`，使用 `apiKey`、`modelName`。
- **客户端**：Langchain4j `QwenStreamingChatModel.builder().apiKey(...).modelName(...).build()`。
- **请求/调用**：`model.chat(chatRequest.getPrompt(), handler)`，流式回调同智谱。工作流场景实现了 `chat(ChatRequest, StreamingChatResponseHandler)`：先 `convertToLangchainRequest(request)` 得到多轮消息，再 `model.chat(chatRequest, handler)`。

### 3.6 DeepSeek — DeepSeekChatImpl

- **普通模式**：`selectModelByName` 取 `apiHost`、`apiKey`、`modelName`；使用 Langchain4j `OpenAiStreamingChatModel.builder().baseUrl(...).apiKey(...).modelName(...).temperature(0.8).build()`（DeepSeek 兼容 OpenAI 接口）。将 `chatRequest.getMessages()` 与当前 `chatRequest.getPrompt()` 转成 Langchain4j 的 `List<ChatMessage>`，然后 `chatModel.chat(messages, handler)`，流式回写同上。
- **深度思考模式**（`chatRequest.getEnableThinking()==true`）：不走 Langchain4j，自行用 OkHttp 请求 `apiHost + "/v1/chat/completions"`，请求体含 `enable_thinking`、`stream`、历史与当前消息；流式解析 SSE，区分 `reasoning_content`（思考过程）与 `content`（正式回答），分别以 `name("thinking")` 与 `name("answer")` 的 SSE 事件推给前端。
- **工作流**：实现了 `chat(ChatRequest, StreamingChatResponseHandler)`，用同一 `OpenAiStreamingChatModel` 构建方式 + `convertToLangchainRequest` 调用 `chatModel.chat(chatRequest, handler)`。

### 3.7 Ollama — OllamaServiceImpl

- **配置**：`selectModelByName`，使用 `apiHost`（如 http://localhost:11434）、`modelName`。
- **客户端**：ollama4j `OllamaAPI api = new OllamaAPI(host)`，`OllamaChatRequestBuilder.getInstance(chatRequest.getModel())` 构建请求。
- **请求**：将 `chatRequest.getMessages()` 转为 `List<OllamaChatMessage>`（当前实现中角色均设为 USER），builder 拼成 `OllamaChatRequestModel`。
- **调用**：`CompletableFuture.runAsync` 中 `api.chat(requestModel, OllamaStreamHandler)`，streamHandler 内对增量字符串 `emitter.send(substr)`，结束后 `emitter.complete()`。
- **工作流**：实现了 `chat(ChatRequest, StreamingChatResponseHandler)`，使用 `OllamaStreamingChatModel.builder().baseUrl(apiHost).modelName(modelName).build()`，再 `convertToLangchainRequest` + `model.chat(chatRequest, handler)`。

### 3.8 FastGPT — FastGPTServiceImpl

- **配置**：`selectModelByName`，使用 `apiHost`、`apiKey`。
- **客户端**：与 OpenAI 兼容路径相同，`ChatConfig.createOpenAiStreamClient(chatModelVo.getApiHost(), chatModelVo.getApiKey())`。
- **请求**：使用项目内 `FastGPTChatCompletion.builder().messages(messages).detail(true).stream(true).build()`（在 OpenAI 范式上按 FastGPT 文档增加参数）。
- **调用**：`openAiStreamClient.streamChatCompletion(completion, FastGPTSSEEventSourceListener)`，由 FastGPT 专用 listener 解析 SSE 并推送到 emitter；失败时通过 `RetryNotifier.notifyFailure(sessionId)` 通知重试逻辑。

### 3.9 RagFlow — RagFlowServiceImpl

- **配置**：`selectModelByName`；`apiHost` 为 RagFlow 服务地址，`modelName` 在实现中作为 chat_id（聊天助手 ID），`remark` 也可存 chat_id。
- **客户端**：先拼完整 API 路径：`apiHost + String.format("/api/v1/chats_openai/%s/chat/completions", chatId)`，再 `ChatConfig.createOpenAiStreamClient(完整地址, apiKey)`，即把“某 chat 的 OpenAI 兼容端点”当作 base URL。
- **请求**：标准 `ChatCompletion.builder().messages(messages).model(chatRequest.getModel()).stream(true).build()`。
- **调用**：`openAiStreamClient.streamChatCompletion(completion, listener)`，与 OpenAI 兼容一致。

### 3.10 图片识别（image）— ImageServiceImpl

- **配置**：`selectModelByName(chatRequest.getModel())`，需在后台配置 category=image 的模型（如多模态 API）。
- **客户端**：`ChatConfig.createOpenAiStreamClient(chatModelVo.getApiHost(), chatModelVo.getApiKey())`，依赖上游支持多模态（如 vision）的 OpenAI 兼容接口。
- **请求**：`ChatCompletion.builder().messages(messages).model(chatModelVo.getModelName()).stream(true).build()`，其中 `messages` 可由前端传入含图片 URL 或 base64 的结构（如 image_url）。
- **调用**：`openAiStreamClient.streamChatCompletion(completion, listener)`，流式回写与普通 chat 一致。

---

## 四、知识库（RAG）在对话中的参与方式

在 **SseServiceImpl.buildChatMessageList** 中：

1. 若 `chatRequest.getKid()` 为空，仅使用默认向量提示词模板作为系统提示词。
2. 若传入 `kid`：查询知识库信息、取 Embedding 模型配置（`selectModelByName(embeddingModelName)` 或按 vector 分类最高优先级），构造 `QueryVectorBo`（query、kid、apiKey、baseUrl、向量模型名、检索条数等），调用 `vectorStoreService.getQueryVector(queryVectorBo)` 得到近邻片段列表。
3. 将检索到的内容以 USER 消息形式插入 `messages`，再拼知识库系统提示词（如“利用上下文回答”）为一条 SYSTEM 消息插入到 `messages` 头部，并设置 `chatRequest.setSysPrompt`、`chatRequest.setPrompt`（当前轮用户输入）。
4. 随后仍按“模型选择 → ChatServiceFactory → 具体 *ServiceImpl”调用大模型，大模型收到的已是“系统提示词 + 知识库片段 + 历史 + 当前问题”的完整上下文。

因此，RAG 不改变“选哪个对话模型、调哪家 API”，只改变发往该模型的 `messages` 内容。

---

## 五、重试与降级（仅自动选模型时）

当 **autoSelectModel == true** 时，**SseServiceImpl** 使用 **ChatRetryHelper.executeWithRetry**：

- 先用当前选中的模型（如 chat 分类最高优先级）发起调用，并注册失败回调（如 SSE 流报错时由下游调用）。
- 同一模型最多重试 3 次；若仍失败，则通过 `selectFallbackModelByCategoryAndLessPriority(category, currentPriority)` 取同分类下优先级更低的模型，再最多重试 3 次。
- 若降级模型仍失败，向前端发送错误信息并结束 SSE。重试/降级过程中会通过 `chatRequest.setModel(modelForTry.getModelName())` 和 `autoSelectServiceByCategoryAndInvoke(..., modelForTry.getCategory())` 切换模型与服务实例。

非自动选模型时（用户指定 model），不启用该重试与降级逻辑，直接调用一次对应服务。

---

## 六、计费与消息落库

- **BillingChatServiceProxy** 在每次对话前调用 `chatCostService.checkBalanceSufficient(chatRequest)`，不足则直接返回错误并 complete，不调用真实模型。
- 使用 **BillingSseEmitter** 包装原始 SseEmitter，在 `send()` 时把发给前端的片段同时累积到内部 StringBuilder；在 `complete()` 时调用 `saveAiResponseAndBilling()`：用累积的 AI 回复构造一条 ASSISTANT 的 ChatRequest，依次执行 `chatCostService.saveMessage(aiChatRequest)` 与 `chatCostService.publishBillingEvent(aiChatRequest)`，实现回复落库与计费。不同模型返回的 SSE 格式通过多种策略（直接文本、JSON content、SSE data: 等）解析出纯文本再参与计费。

---

## 七、工作流中的 LLM 调用

- **WorkflowUtil.streamingInvokeLLM**（如 LLM 节点执行）：根据节点配置的 `category`、`modelName` 构建 `ChatRequest`（messages 来自工作流上下文与系统提示词），通过 **ChatServiceFactory.getOriginalService(category)** 拿到**未包装计费代理**的 `IChatService`。
- 若该实现支持 `chat(ChatRequest, StreamingChatResponseHandler)`（如 **QianWen、DeepSeek、Ollama**），则使用 Langchain4j 的 `StreamingChatGenerator` 等将 handler 传入，流式结果写回工作流状态；否则走默认的 `chat(chatRequest, SseEmitter)` 或抛 UnsupportedOperationException。
- 工作流场景的计费由工作流模块另行处理，不经过 BillingChatServiceProxy。

---

## 八、小结表：按模型类型看调用要点

| 模型类型 | 配置主用字段 | 客户端/SDK | 是否流式 | 工作流 handler 支持 |
|----------|--------------|------------|----------|----------------------|
| chat (OpenAI 兼容) | apiHost, apiKey, modelName | OpenAiStreamClient | 是 | 否 |
| DIFY | apiHost, apiKey | dify-java-client DifyClient | 是 | 否 |
| Coze | apiHost, apiKey, modelName(BotID) | coze-api CozeAPI | 是 | 否 |
| 智谱 | apiKey, modelName | Langchain4j ZhipuAiStreamingChatModel | 是 | 否 |
| 通义千问 | apiKey, modelName | Langchain4j QwenStreamingChatModel | 是 | 是 |
| DeepSeek | apiHost, apiKey, modelName | Langchain4j OpenAiStreamingChatModel / OkHttp(思考模式) | 是 | 是 |
| Ollama | apiHost, modelName | ollama4j OllamaAPI / Langchain4j OllamaStreamingChatModel | 是 | 是 |
| FastGPT | apiHost, apiKey | OpenAiStreamClient + FastGPTChatCompletion | 是 | 否 |
| RagFlow | apiHost, apiKey, modelName(chat_id) | OpenAiStreamClient（URL 含 chat_id 路径）| 是 | 否 |
| image | apiHost, apiKey, modelName | OpenAiStreamClient（多模态 messages）| 是 | 否 |

以上即为 RuoYi AI 中系统调用各大模型的端到端流程与各实现要点，便于二次开发、排查问题与扩展新模型。
