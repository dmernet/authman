# 10 OAuth Gateway 产品模型与 V1 规划

> 状态：产品概念模型与目标需求基线；技术细节仍需评审。OAuth Gateway 就是 AuthMan 本身的产品定位。本文定义 Integration、Application、Connection 的业务含义；当前代码尚未按这三个实体拆分数据模型。本文补充 [06 需求规格](06-需求规格-261211.md) 与 [08 技术与安全需求](08-技术与安全需求.md)，不代表其中所有目标都已实现。当前代码现状见 [09 软件需求说明书](09-软件需求说明书.md)。

## 1. 产品方向

AuthMan 就是面向 AI Agent、自动化平台和 SaaS 开发者的 OAuth Gateway，即 OAuth 与连接管理基础设施。核心职责是统一第三方平台授权、连接生命周期和令牌续期，并通过 REST API 与 MCP Server 提供给下游使用。

产品重点放在授权和连接基础能力。第三方平台的业务操作封装、数据同步和数据标准化不作为首期核心；先提供凭证访问与通用 API 调用能力，再按用户需求扩展平台专用能力。

### 目标用户与场景

- AI Agent 开发者：让 Agent 在获授权范围内访问第三方账户。
- 自动化平台用户和集成团队：让 n8n、Dify、Coze 等工作流复用连接。
- SaaS 开发者：复用授权、回调和令牌生命周期管理能力。
- 企业内部 IT 与自动化团队：集中管理多个第三方平台及业务环境的授权连接。

已有平台适配代码应先盘点并复用经过验证的逻辑，再按统一接口逐步整理；不预设推倒重写。

## 2. 核心领域模型

产品模型将第三方平台、该平台开发者后台创建的应用，以及向应用授权的广告账户明确分开：

```text
Integration（平台，例如百度营销、Google Ads）
  └── Application（在该平台开发者后台创建的应用）
        └── Connection（广告账户向应用授权后形成的连接，持有该授权的 token）
```

举例：百度营销是一个 Integration；在百度营销开发者后台创建的生产应用和测试应用是两个 Application；某个广告账户分别向这两个应用授权，会形成两个独立的 Connection。OAuth Gateway 管理这些对象之间的关系和连接令牌生命周期。

### 2.1 Integration

Integration 就是一个第三方平台，例如百度营销或 Google Ads。它承载该平台的通用协议和适配能力，包括授权端点、令牌端点、刷新规则、API 基础地址、平台特有参数与 Provider Adapter。Integration 保存平台级定义，不保存具体 Application 的 Client Secret。

候选平台不限于当前支持的百度营销、小红书、360 和巨量引擎；Google、Microsoft、Meta、Slack、Shopify、Salesforce 等属于潜在扩展，不是当前已支持平台承诺。

### 2.2 Application

Application 是在某个平台的开发者后台创建的一份具体应用实例。一个 Integration 可以对应多个 Application，例如生产与测试应用；不同应用可能有不同的 Client ID、Secret、Scopes、Redirect URI、审核状态和权限。OAuth Gateway 需要管理这些应用配置，并在授权流程中使用正确的应用信息。

规划字段包括 Integration 关联、名称、用途/环境、Client ID、加密存储的 Client Secret、Scopes、Redirect URI、应用状态、所属 Workspace/租户及平台扩展配置。应用来源可考虑平台默认应用、客户自定义应用和内部私有应用；具体共享和归属规则待确认。

### 2.3 Connection

Connection 是具体广告账户向某个 Application 完成授权后建立的连接，也是 access token、refresh token、授权状态和有效期的归属对象。一个 Application 可以收到多个广告账户的授权；同一广告账户向不同 Application 授权时，应形成不同 Connection，因为权限、令牌和撤销状态可能不同。平台返回的外部账户标识用于识别 Connection 对应的广告账户。

规划字段包括 Application 关联、外部广告账户 ID 与非敏感元数据、连接状态、凭证引用、令牌到期时间、实际授予 Scopes、最近刷新时间和错误/重新授权状态。核心表倾向命名为 `connections`，突出“广告账户已向应用授权”的关系语义。

### 2.4 Workspace、Project 与 Consumer

Workspace 用于租户、团队和资源归属；Project 表示下游业务项目。Connection 不直接归属于单个 Project，可被多个项目复用；通过 `project_connections` 等授权关系控制项目对 Connection 的使用范围。Consumer 是 REST 客户端、MCP 客户端、n8n、自研应用或 AI Agent 等调用方。

Workspace、Application 的归属和共享方式、Project 的权限边界、Consumer 身份如何映射到项目，均需在数据库和权限设计阶段确认。多租户隔离是目标设计，不是当前实现能力。

## 3. V1 目标范围

本讨论稿将原先分开的 Phase 1、2、3 合并为一个完整 V1：OAuth Core、下游 REST API/Proxy 与 MCP 一起交付，避免先交付孤立的授权/令牌模块后再改变核心领域模型。下表是目标范围，具体验收需与 06/08 的需求编号和优先级统一。

| 模块 | V1 目标 |
|---|---|
| Integration | 平台定义、Provider Adapter、OAuth 协议和 API 配置 |
| Application | 多 OAuth 应用、Client ID/Secret、Scope、Redirect URI 管理 |
| Connection | 授权、回调、状态查询、撤销和重新授权 |
| Token Engine | 主动与按需刷新、并发控制、Refresh Token Rotation 安全落库 |
| REST API | Connection 查询、授权凭证访问和受控 API Proxy |
| MCP Server | Connection/状态查询、令牌相关操作和通用 API 调用，遵循与 REST 相同的权限边界 |
| Dashboard | 平台、Application、Connection 管理 |
| Security | 凭证加密、调用权限隔离、审计及日志脱敏 |
| Observability | 刷新记录、API 请求记录、错误监控与必要告警 |

REST 与 MCP 是同一核心服务的接口适配层，不得各自实现 OAuth、Connection 或 Token 生命周期逻辑。

## 4. 目标架构与适配器

目标架构总览见 [authman-architecture-v2.0.svg](authman-architecture-v2.0.svg)；图中已区分当前代码基线与 V1 目标组件。

```text
REST Client / MCP Client / Automation / SaaS
                    │
           REST API / MCP Server
                    │
                Core Service
     Integration · Application · Connection
       OAuth · Token · Proxy · Permission
                    │
            Provider Adapter Layer
                    │
          Database / Queue / Key Service
```

核心服务候选职责包括 Integration、Application、Connection、OAuth、Token、Proxy、Permission/Auth、Audit/Event。基础设施可随规模和部署要求演进；PostgreSQL、Redis、任务队列和 KMS 是候选方案，不是已确认的技术选型。

Provider Adapter 应提供统一的授权 URL 生成、授权码交换、令牌刷新等能力，并允许撤销令牌、用户信息查询和 API 请求等可选能力。不能假设所有平台支持相同流程、Scopes、撤销、Refresh Token Rotation 或错误码；适配器应保留平台特有扩展。当前 `app/platforms/` 是已有适配实现的盘点起点。

## 5. Token Engine 目标行为

### 主动刷新

后台任务按各 Provider 的刷新策略扫描临近到期的令牌。提前量应可按平台或应用配置，避免把当前固定的 2 小时策略套用于所有平台。

### 按需刷新与 Proxy 调用

当下游请求凭证或代理 API 时，核心服务检查 Connection 状态和令牌有效期；需要时刷新，再按调用模式返回凭证或向第三方发起请求。对明确可归因于令牌过期的错误，可进行有限重试。

### 必须处理的异常场景

| 场景 | 目标处理 |
|---|---|
| Refresh Token 过期或授权撤销 | 将 Connection 标为需重新授权/失效，停止继续使用旧凭证 |
| Refresh Token Rotation | 新令牌及有效期原子持久化，防止旧 Refresh Token 已失效而新值丢失 |
| 并发刷新或多实例同时请求 | 对同一 Connection 互斥，避免重复刷新和覆盖新凭证 |
| 刷新失败或平台限流 | 错误分类、有限重试、退避；达到条件时告警并保留状态 |
| 用户主动撤销 | 更新连接状态并停止提供凭证 |

刷新策略需尊重 Provider 的限制和配额，并确保某条连接的失败不会阻塞其他连接。

## 6. REST API 与 MCP 能力

### 6.1 Credential API

供下游自行调用第三方 API。候选形式：

```http
GET /v1/connections/{connection_id}/credentials
```

响应可包含 Access Token、Token 类型、过期时间和授予 Scopes；是否返回明文令牌须受调用者权限、最小权限和审计策略控制。请求时应在必要时完成令牌刷新。

### 6.2 Proxy API

供下游不接触令牌而通过 AuthMan 调用第三方 API。候选形式：

```http
POST /v1/connections/{connection_id}/proxy
```

核心流程：查找连接、校验调用者权限、按需刷新、注入认证信息、调用平台 API、返回结果并记录必要元数据。代理目标应由 Integration/Provider 配置约束，不能成为任意 URL 转发服务。

### 6.3 MCP Server

MCP Server 复用 Core Service，并遵循相同的调用者身份、项目范围、Connection 权限和审计规则。通用工具候选包括连接列表/状态查询、凭证获取、刷新、撤销和 `call_api`。V1 优先评估通用 `call_api`；热门平台的语义化工具可后续增加。工具名称、输入输出 Schema 与 06 中 FR-24 需统一维护。

## 7. Proxy 安全边界

Proxy API 上线前至少需要明确并落实：

- 仅允许 HTTPS 和配置过的目标域名/主机，校验 DNS 解析及重定向，防止 SSRF。
- 限制 HTTP 方法、请求路径、请求头及可传递的认证信息。
- 设置请求体、响应体、连接和整体超时上限，并定义重试边界。
- 禁止将 Access Token、Refresh Token、Client Secret 写入普通日志或错误响应。
- 记录调用者、Connection、目标平台、结果和时延等必要审计/观测字段，避免记录敏感正文。

具体白名单粒度、私有网络地址拦截规则、响应过滤和配额策略需要结合 Provider API 形态进一步定义，并与 08 的 SEC/OPS 条目合并，避免重复或冲突。

## 8. 数据存储与技术选型

讨论中的目标表包括：`workspaces`、`projects`、`integrations`、`applications`、`application_scopes`、`connections`、`credentials`、`project_connections`、`oauth_states`、`token_refresh_logs`、`api_request_logs`、`audit_logs` 和 `webhooks`。这是候选模型，不是一次性交付清单；应先确认实体归属、连接共享和凭证版本/轮换策略，再制定迁移方案。

初步选型意见包括 TypeScript + NestJS/Fastify、PostgreSQL、Prisma/Drizzle、BullMQ + Redis、官方 MCP SDK、Next.js 和 KMS/Envelope Encryption。以上均为可选项。是否保留当前 Python/FastAPI、SQLite 与 SQLAdmin，需要基于代码盘点、部署规模、团队能力和迁移成本评审；不能仅为技术栈统一而重写已验证的平台逻辑。

## 9. 与现有文档及代码的关系

- [09 软件需求说明书](09-软件需求说明书.md) 描述当前可观察的代码行为，是现状基线。
- [06 需求规格](06-需求规格-261211.md) 与 [07 后台功能清单](07-后台功能三级清单.md) 保存已整理的目标需求；本文件补充 OAuth Gateway、Connection、Proxy API 和更完整 V1 的产品方向。合并需求时需统一术语、编号、范围和优先级。
- [08 技术与安全需求](08-技术与安全需求.md) 已覆盖部分加密、状态校验、刷新并发、轮换、审计和 MCP 边界；本文件的新增 Proxy 要求需映射到 SEC/REL/OPS 编号后再作为验收条目。
- 当前实现只有 `Tokens` 记录及四个平台适配器，尚未将 Integration、Application 和 Connection 拆成独立数据实体，也没有 Workspace/Project、Credential API、Proxy API 或 MCP 路由。产品概念适用于 AuthMan 本身，但这些模型和接口仍需在代码中实现，不能当作现状能力对外承诺。

## 10. 待确认事项

1. 对外产品名称，以及 V1 的目标用户和租户边界。
2. Integration/Application/Connection 的字段、归属和去重规则；同一外部账号跨 Application 的连接展示方式。
3. 平台默认 Application、客户自定义 Application 与私有 Application 的凭证责任和共享政策。
4. Workspace、Project、Consumer、API Key 与 MCP Client 的身份关联和授权模型。
5. Proxy API 的各平台 Host/Path 白名单和请求、响应边界。
6. Proxy 的 Host/Path 白名单、请求限制、响应过滤和配额策略。
7. 凭证读取接口是否允许返回明文令牌，哪些角色/项目可调用以及如何审计。
8. MCP 通用工具、连接撤销能力与 FR-24 既有工具清单的对齐方式。
9. 技术栈、数据库、队列、密钥服务及现有 SQLite 数据迁移策略。
10. 现有四个平台及其他已验证平台的适配成熟度、Token Rotation、撤销和配额行为。

附件中的“下次对话提示”属于文档使用提示，不是产品需求或实现约束，故未纳入需求条目。
