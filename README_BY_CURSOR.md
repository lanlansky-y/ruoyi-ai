# RuoYi AI

## 📋 项目简介

- **一句话描述**：基于 Spring Boot 的企业级 AI 助手平台，深度集成 FastGPT、扣子(Coze)、DIFY 等主流 AI 平台，提供 RAG 知识库、知识图谱、数字人、工作流编排与多模型对话能力。
- **项目背景/目标**：在若依(RuoYi) 企业级快速开发框架之上，构建开箱即用的智能 AI 中台，支持多模型接入、私有知识库、AI 流程编排与统一聊天接口，满足企业数据安全与可扩展需求。

---

## 🛠️ 技术架构

| 层级 | 技术选型 | 版本 |
|------|---------|------|
| 基础框架 | Spring Boot | 3.4.4 |
| JDK | Java | 17 |
| 构建工具 | Maven | - |
| ORM | MyBatis-Plus | 3.5.11 |
| MyBatis | MyBatis | 3.5.16 |
| 数据库 | MySQL | 8.0.33 |
| 多数据源 | dynamic-datasource (Baomidou) | 4.3.1 |
| 连接池 | HikariCP | (Spring Boot 管理) |
| 缓存 | Redis + Redisson | Redisson 3.20.1 |
| 权限认证 | Sa-Token + JWT | 1.34.0 |
| API 文档 | SpringDoc OpenAPI + Knife4j | springdoc 2.8.13 / knife4j 4.4.0 |
| AI 对话/多模型 | Spring AI (MCP Client) + chatgpt-java | Spring AI 1.0.0-M7 |
| RAG/知识库 | Langchain4j | 1.0.0-beta4（知识库/图谱） |
| 知识图谱 | Neo4j Driver + Langchain4j Neo4j | neo4j-driver 5.26.0 / langchain4j-neo4j 1.2.0-beta8 |
| 向量库 | Weaviate / Milvus | 由配置选择 |
| 工作流编排 | LangGraph4j + Langchain4j | langgraph4j 1.5.3 等 |
| 文档解析 | Apache PDFBox / Tika / POI | pdfbox 2.0.27 等 |
| Web 容器 | Undertow | (Spring Boot 管理) |
| 工具库 | Hutool | 5.8.35 |
| 对象映射 | MapStruct-Plus | 1.2.1 |
| 分布式锁 | Lock4j (Redisson) | 2.2.4 |
| Excel | EasyExcel | 3.2.1 |
| 短信 | 阿里云 / 腾讯云 SDK | 见根 pom |
| 对象存储 | AWS S3 兼容 (OSS) | aws-java-sdk-s3 1.12.400 |

---

## 📁 项目结构

```
ruoyi-ai/
├── pom.xml                          # 根 POM：版本、依赖管理、模块聚合
├── ruoyi-admin/                     # 🚀 Web 入口（启动模块）
│   ├── pom.xml
│   └── src/main/
│       ├── java/org/ruoyi/
│       │   ├── RuoYiAIApplication.java   # 主启动类
│       │   ├── controller/               # 认证、验证码、首页
│       │   │   ├── AuthController.java
│       │   │   ├── CaptchaController.java
│       │   │   └── IndexController.java
│       │   └── ...
│       └── resources/
│           ├── application.yml            # 主配置（端口、Sa-Token、MyBatis、向量库、知识图谱等）
│           └── application-dev.yml        # 开发环境：数据源、Redis、短信、PDF 等
├── ruoyi-common/                    # 通用能力模块（BOM + 多子模块）
│   ├── pom.xml
│   ├── ruoyi-common-bom/            # 依赖版本 BOM
│   ├── ruoyi-common-core/           # 核心工具、OkHttp、MapStruct、Hutool
│   ├── ruoyi-common-web/            # Web、Undertow、Actuator
│   ├── ruoyi-common-mybatis/        # MyBatis-Plus、多数据源、加密
│   ├── ruoyi-common-redis/          # Redis、Redisson
│   ├── ruoyi-common-satoken/        # Sa-Token 认证
│   ├── ruoyi-common-security/       # 安全、XSS、权限排除
│   ├── ruoyi-common-doc/            # 文档/接口注解
│   ├── ruoyi-common-log/            # 日志
│   ├── ruoyi-common-oss/            # 对象存储
│   ├── ruoyi-common-excel/          # Excel 导入导出
│   ├── ruoyi-common-chat/           # 对话相关：WebSocket、Azure OpenAI、智谱等
│   ├── ruoyi-common-sms/            # 短信
│   ├── ruoyi-common-mail/           # 邮件
│   ├── ruoyi-common-pay/            # 支付
│   ├── ruoyi-common-tenant/         # 多租户
│   ├── ruoyi-common-idempotent/     # 幂等
│   ├── ruoyi-common-ratelimiter/    # 限流
│   ├── ruoyi-common-encrypt/        # 加解密
│   ├── ruoyi-common-sensitive/     # 脱敏
│   ├── ruoyi-common-json/           # JSON
│   └── ruoyi-common-translation/    # 翻译
├── ruoyi-modules/                   # 业务模块
│   ├── pom.xml
│   ├── ruoyi-system/               # 系统管理：用户、角色、菜单、部门、字典、租户、OSS、通知、监控
│   ├── ruoyi-chat/                 # AI 对话与三方 API：模型、会话、消息、知识库、MCP、MidJourney/Luma/Suno、支付
│   ├── ruoyi-generator/            # 代码生成：Gen、Schema
│   ├── ruoyi-graph/                # 知识图谱：Neo4j、图谱实例、查询
│   ├── ruoyi-workflow/             # 工作流：编排、运行时、管理端
│   ├── ruoyi-aihuman/              # 数字人：配置、火山引擎等
│   └── ruoyi-wechat/               # 微信：企业微信门户、用户、服务
├── ruoyi-modules-api/              # 业务 API 抽象（供模块间依赖）
│   ├── ruoyi-system-api/
│   ├── ruoyi-chat-api/             # Spring AI MCP、OpenAI、DIFY、Coze、Langchain4j 等
│   ├── ruoyi-knowledge-api/        # 知识库 RAG：Langchain4j、Weaviate、Milvus、Ollama、文档解析
│   └── ruoyi-workflow-api/         # 工作流 API、LangGraph4j
├── ruoyi-extend/                   # 扩展（可选独立运行）
│   ├── ruoyi-mcp-server/           # Spring AI MCP Server（工具暴露）
│   └── ruoyi-ai-copilot/           # AI 编程助手（Spring AI、Copilot）
├── script/
│   ├── sql/                        # 初始化脚本
│   │   └── ruoyi-ai.sql
│   ├── docker/                     # Weaviate、MinIO、Neo4j 等
│   └── deploy/                     # 部署与构建脚本
├── docs/                           # 文档（如 RAG 排查等）
└── image/                          # 图片资源
```

---

## 📦 功能模块梳理

### 分层与包结构

- **Controller**：`ruoyi-admin`、`ruoyi-modules/*/controller`、`ruoyi-extend/*/controller`
- **Service**：各模块 `service` 包
- **DAO**：MyBatis-Plus，`mapper` 包 + `*Mapper.xml`（`classpath*:mapper/**/*Mapper.xml`），实体 `domain` 包

### 核心业务领域与接口前缀

| 领域 | 模块 | 主要 Controller / 路径示例 |
|------|------|----------------------------|
| 认证与入口 | ruoyi-admin | `/auth`、`/captcha`、首页 |
| 系统管理 | ruoyi-system | `/system/user`、`/system/role`、`/system/menu`、`/system/dept`、`/system/config`、`/system/dict/*`、`/system/tenant/*`、`/system/notice`、`/system/post`、`/system/user/profile` |
| 资源与监控 | ruoyi-system | `/resource/oss`、`/resource/oss/config`、`/monitor/logininfor`、`/monitor/operlog`、`/monitor/online`、`/monitor/cache` |
| AI 对话与模型 | ruoyi-chat | `/system/model`、`/system/session`、`/system/message`、`/chat/config`、`/chat/send`（安全排除）、`/system/payOrder` |
| 知识库 RAG | ruoyi-chat | `/knowledge`、`/knowledgeRole`、`/knowledgeRoleGroup` |
| 提示词与 MCP | ruoyi-chat | `/operator/mcpInfo`、`/api/sse`；Prompt 模板等 |
| 三方 AI/绘画 | ruoyi-chat | `/mj/*`、`/luma`、`/sunoapi` |
| 代码生成 | ruoyi-generator | `/tool/gen`、`/dev/schema`、`/dev/schemaField`、`/dev/schemaGroup` |
| 知识图谱 | ruoyi-graph | `/graph/instance`、`/graph/query`、`/graph/test` |
| 工作流 | ruoyi-workflow | `/workflow`、`/workflow/runtime`、`/admin/workflow`、`/admin/workflow/component` |
| 数字人 | ruoyi-aihuman | `/aihuman/info`、`/aihuman/aihumanConfig`、`/aihuman/aihumanRealConfig`、`/aihuman/volcengine` |
| 微信 | ruoyi-wechat | `/wx/cp` 等 |

### 关键 API 与文档

- **接口文档**：SpringDoc + Knife4j，配置在 `application.yml`（`springdoc`、`knife4j`），扫描包 `org.ruoyi`。
- **访问路径**：`/v3/api-docs`、`/doc.html`、`/swagger-ui/**` 等（已在安全排除列表中）。
- **无需认证的路径示例**：`/system/model/modelList`、`/chat/send`、`/chat/upload`、`/resource/oss/upload`、`/auth/reset/password`、支付回调、工作流相关、静态资源、Actuator 等（见 `security.excludes`）。

---

## ⚙️ 运行环境与配置

### JDK 与构建

- **JDK**：17
- **Maven**：3.x，使用根目录 `pom.xml` 构建；默认激活 profile：`dev`（可选 `local`、`prod`）。

### 端口与上下文

- **端口**：`server.port: 6039`（在 `application.yml`）。
- **上下文路径**：`server.servlet.context-path: /`。

### 主要配置项与环境变量

| 类型 | 配置项 / 环境 | 说明 |
|------|----------------|------|
| 环境 | `spring.profiles.active` | 由 Maven profile 注入：`@profiles.active@`，对应 `application-{profile}.yml` |
| 数据源 | `spring.datasource.dynamic.datasource.master` | 开发环境见 `application-dev.yml`（MySQL URL、用户名、密码） |
| Redis | `spring.data.redis` / `redisson` | 主机、端口、database、单机/集群 |
| Sa-Token | `sa-token` | token 名称、超时、JWT 密钥等 |
| 向量库 | `vector-store.type` | `weaviate` / `milvus`；对应 `vector-store.weaviate` 或 `vector-store.milvus` |
| 知识图谱 | `knowledge.graph.enabled`、`knowledge.graph.database-type` | 是否启用、neo4j / apache-age；Neo4j 连接在注释块 `#neo4j:` |
| Spring AI | `spring.ai.openai`、`spring.ai.mcp` | API Key、base-url、MCP 客户端等 |
| WebSocket | `websocket.enabled`、`websocket.path` | 是否启用、路径（如 `/resource/websocket`） |
| 多租户 | `tenant.enable` | 是否开启多租户 |
| 日志 | `logging.level` | 包级别日志，如 `org.ruoyi: @logging.level@` |

生产或容器部署时，可通过环境变量覆盖上述配置（Spring Boot 标准绑定）。

---

## 🚀 构建与运行

### 前置条件

- JDK 17
- Maven 3.6+
- MySQL 8.0（执行 `script/sql/ruoyi-ai.sql` 初始化库表）
- Redis（开发环境端口示例：16379）
- 若使用向量库：Weaviate 或 Milvus（参见 `script/docker` 等）
- 若使用知识图谱：Neo4j（可选，配置 `knowledge.graph.enabled=true` 及 Neo4j 连接信息）

### 编译打包

```bash
# 根目录
cd /path/to/ruoyi-ai
mvn clean install -DskipTests
```

指定环境：

```bash
mvn clean install -DskipTests -P prod
```

### 启动应用

```bash
cd ruoyi-admin
mvn spring-boot:run
```

或先打包再运行：

```bash
mvn clean package -DskipTests -P dev
java -jar ruoyi-admin/target/ruoyi-admin.jar
```

启动成功后控制台输出：`(♥◠‿◠)ﾉﾞ  RuoYiAI启动成功   ლ(´ڡ`ლ)ﾞ`。

### 接口文档

- 启动后访问：`http://localhost:6039/doc.html`（Knife4j）或 `http://localhost:6039/v3/api-docs`。

---

## 📌 其他说明

- **前端项目**：用户端与管理端为独立仓库（如 ruoyi-web、ruoyi-admin 前端），需分别部署。
- **扩展模块**：`ruoyi-mcp-server`、`ruoyi-ai-copilot` 可独立运行，各有自己的 `Application` 与 `application.yml`。
- **版本号**：项目版本由根 POM 的 `revision` 属性统一管理（当前为 1.0.0），配置中通过 `${revision}` 引用。
- **完整使用与部署**：可参考官方文档（如 [doc.pandarobot.chat](https://doc.pandarobot.chat)）与仓库内 `docs/`、`script/deploy/`。

---

*本文档由 Cursor 根据项目结构与源码分析自动生成，便于快速了解技术栈、模块划分与运行方式。*
