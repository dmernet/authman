# 小红书聚光 OAuth 接入说明

本文针对用户提供的小红书广告营销开放平台文档（聚光业务），不适用于小红书账号登录类 Open Platform OAuth。授权域名、参数命名和 Token API 均应按聚光应用的实际权限与平台最新文档确认。

## 1. 流程概览

```text
AuthMan 构造聚光授权 URL
  → 广告主登录并选择/同意授权
  → 回调携带 auth_code 与 state
  → AuthMan 关联应用和授权会话
  → POST access_token（JSON）
  → 保存 Token、用户及授权广告主信息
  → 到期前用 refresh_token 换取新 Token
```

当前 AuthMan 适配器使用 `auth_code` 作为回调授权码字段。它与常见 OAuth `code` 命名不同。

## 2. 端点与授权请求

| 用途 | 当前 AuthMan 配置 |
|---|---|
| 授权页 | `https://ad.xiaohongshu.com/aurora/oauth2/authorize` |
| 换取 Token | `https://adapi.xiaohongshu.com/api/open/oauth2/access_token` |
| 刷新 Token | `https://adapi.xiaohongshu.com/api/open/oauth2/refresh_token` |
| 回调 | Application 登记的回调地址；仓库示例为 `/auth/xiaohongshu` |

当前授权 URL query 参数：

| 参数 | 值/来源 |
|---|---|
| `client_id` | Application Client ID |
| `redirect_uri` | 登记的回调地址 |
| `response_type` | 固定 `code` |
| `state` | 授权请求状态值 |

当前适配器没有附加 `scope` 参数。聚光应用权限和授权范围可能由平台应用审核/配置决定；如官方文档要求 URL 传 Scope，应将 Scope 显式纳入应用配置和授权参数，不能假设当前实现已传递。

## 3. 回调处理

| 参数 | 用途 |
|---|---|
| `auth_code` | 换取 Token 的一次性授权码。 |
| `state` | 回传授权请求状态，并用于关联 AuthMan 内部应用/授权会话。 |
| `error`、`error_description` | 通用回调入口支持的平台失败信息。 |

当前 `auth.py` 把回调 `state` 直接作为 `appId` 查找应用配置，并进一步查找用户 ID。该行为只是当前实现的内部查找方式，不能作为安全的 OAuth state 设计：正式实现应使用随机、一次性 state，并在服务端保存其与 Application/授权会话的映射；不要把 App ID、用户 ID 等业务标识直接当作 state。

## 4. 使用授权码换取 Token

当前适配器使用 HTTPS `POST`、JSON 请求体和 `Content-Type: application/json;charset:utf-8`：

```json
{
  "app_id": 123,
  "auth_code": "<回调 auth_code>",
  "secret": "<Application Secret>"
}
```

当前代码要求响应顶层 `code == 0`，然后由通用字段提取器从根对象或 `data` 对象读取 Token。建议字段映射如下：

| AuthMan 标准字段 | 平台响应候选字段 |
|---|---|
| Access Token | `access_token` |
| Access Token 剩余有效期（秒） | `access_token_expires_in` 或 `expires_in` |
| Refresh Token | `refresh_token` |
| Refresh Token 剩余有效期（秒） | `refresh_token_expires_in` |
| 授权用户标识 | `user_id` / `userId` |
| 广告主账户 | 视应用类型读取 `advertiser_id` 或授权广告主列表中的 `advertiser_id` |

平台响应中的用户 ID 与广告主 ID 是不同概念。Connection 的外部账户身份应按产品选定的资源粒度保存；服务商/代理商应用若一次授权涉及多个广告主，必须确认是否需要为每个广告主建立独立 Connection，不能把授权用户 ID 当作广告主 ID。

## 5. 刷新 Token

当前请求为 HTTPS `POST` JSON：

```json
{
  "app_id": 123,
  "secret": "<Application Secret>",
  "refresh_token": "<当前 Refresh Token>"
}
```

响应业务成功条件仍为顶层 `code == 0`。当前实现接收完整响应并交给通用字段提取器；返回的新 `access_token`、`refresh_token` 和两者剩余有效期应按平台实际响应原子保存。不要根据某个 Token 的有效期推算另一个 Token 的有效期；刷新 Token 的续期策略以平台文档/响应为准。

## 6. 当前 AuthMan 实现注意事项

- 适配器路径：[`app/platforms/xiaohongshu.py`](../app/platforms/xiaohongshu.py)；回调入口：[`app/api/auth.py`](../app/api/auth.py)；通用字段提取：[`app/services/tokens.py`](../app/services/tokens.py)。
- 当前 Access Token 与 Refresh Token 地址都使用广告营销 API 域名 `adapi.xiaohongshu.com`；不要误替换成账号登录开放平台 `openaccount.xiaohongshu.com` 的 OAuth 地址。
- 当前适配器未把 Scope 纳入授权 URL；目标聚光应用需核对授权范围由 URL、应用审核权限还是平台后台配置决定。
- 当前 `auth.py` 从 state 查询应用和用户信息，正式 Connector 应改为服务端一次性 state 会话映射。
- `xiaohongshu.py` 会记录包含 `secret` 的请求 payload 和原始响应；这会造成应用 Secret/Token 泄露，生产日志必须脱敏并避免记录敏感请求体。
- App ID、Secret 和回调地址当前为代码配置占位值；规划模型应由 Application 保存凭据，Connector 仅保存协议映射。

## 7. 参考资料

- [小红书聚光开放平台文档（articleId 3195）](https://ad-market.xiaohongshu.com/docs-center?bizType=943&articleId=3195)
- [小红书聚光开放平台文档（articleId 4929）](https://ad-market.xiaohongshu.com/docs-center?bizType=943&articleId=4929)
- [AuthMan 小红书适配器](../app/platforms/xiaohongshu.py)
