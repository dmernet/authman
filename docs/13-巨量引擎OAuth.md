# 巨量引擎 OAuth 接入说明

本文说明当前 AuthMan `JuliangPlatform` 使用的巨量引擎授权流程。巨量引擎应用可能对应不同产品线、权限和授权资产类型；链接中的 OAuth 文档及目标应用后台配置是最终依据，以下“当前实现”不代表所有巨量产品线都使用相同配置。

## 1. 流程概览

```text
AuthMan 生成授权链接
  → 巨量引擎登录并选择授权范围/账户
  → 回调携带 auth_code、state 及应用相关参数
  → AuthMan 关联 Application 和授权会话
  → POST access_token（JSON）
  → 保存 Access/Refresh Token 与授权主体信息
  → 到期前 POST refresh_token
```

当前代码使用 `auth_code` 作为授权码参数名，并通过授权 Scope `advertiser` 请求账户授权。

## 2. 端点与授权请求

| 用途 | 当前 AuthMan 配置 |
|---|---|
| 授权页 | `https://open.oceanengine.com/audit/oauth.html` |
| 换取 Token | `https://api.oceanengine.com/open_api/oauth2/access_token/` |
| 刷新 Token | `https://api.oceanengine.com/open_api/oauth2/refresh_token/` |
| 查询授权账户（校验用） | `https://api.oceanengine.com/open_api/2/user/info/` |
| 回调 | Application 登记的回调地址；仓库示例为 `/auth/juliang` |

授权链接 query 参数：

| 参数 | 当前值/来源 |
|---|---|
| `app_id` | Application App ID |
| `state` | 授权会话状态值 |
| `scope` | 当前代码固定为 `advertiser` |
| `redirect_uri` | Application 回调地址 |

链接中的 `redirect_uri` 必须 URL 编码，并与巨量引擎应用后台登记的地址完全一致。Scope、资产类型和授权范围需要与应用审核权限相匹配；当前代码未提供 Scope 编辑界面。

## 3. 回调处理

当前 AuthMan 回调入口支持以下相关参数：

| 参数 | 用途 |
|---|---|
| `auth_code` | 传入 Token 交换 API 的一次性授权码。 |
| `state` | 授权请求状态；应原样返回并由服务端验证。 |
| `app_id` | 当前 `auth.py` 用它定位应用凭据和内部用户/账号记录。 |
| `error`、`error_description` | 通用 OAuth 错误参数。 |

需要确认目标巨量产品线回调实际返回哪些字段。`app_id` 是应用标识还是回调中的其他标识，应按官方回调契约区分；不能在缺少回调样例时把它当作授权账户 ID。

**安全要求：**state 应是 AuthMan 生成的随机、短时、一次性值，并绑定 Application；回调的 App/账户业务参数只能作为平台数据校验，不能代替 state 校验。当前实现从回调 `app_id` 查询内部记录，没有体现完整的 state 校验流程。

## 4. 使用授权码换取 Token

当前请求为 HTTPS `POST`，`Content-Type: application/json`，请求体：

```json
{
  "app_id": 123456,
  "secret": "<Application Secret>",
  "auth_code": "<回调 auth_code>"
}
```

当前适配器未在请求体中发送 `grant_type`。若目标应用/接口文档要求该字段或使用其他 API 版本，需按对应契约更新配置或适配器，不能直接套用其他巨量 API 示例。

当前代码要求响应顶层 `code == 0`，随后将响应交给通用字段提取器。常见字段映射候选：

| AuthMan 标准字段 | 响应字段候选 |
|---|---|
| Access Token | `access_token` |
| Refresh Token | `refresh_token` |
| Access Token 有效期 | `expires_in` / `access_token_expires_in` |
| Refresh Token 有效期 | `refresh_token_expires_in` |
| 登录用户 ID | `user_id` |
| 授权广告账户 | 以对应接口返回的 advertiser/account 列表字段为准 |

如果一次授权包含多个广告账户，应单独处理“授权用户/组织”和“可操作广告账户”的对应关系；当前扁平 Token 记录不能自动表达多账户授权关系。

## 5. 刷新 Token

当前请求为 HTTPS `POST` JSON：

```json
{
  "app_id": 123456,
  "secret": "<Application Secret>",
  "refresh_token": "<当前 Refresh Token>"
}
```

响应同样要求顶层 `code == 0`。刷新成功后需处理返回的新 Refresh Token 及有效期；如响应缺少新 Refresh Token，应依据平台契约保留旧值或标记重新授权，不能清空仍有效的凭据。

## 6. 当前 AuthMan 实现注意事项

- 适配器路径：[`app/platforms/juliang.py`](../app/platforms/juliang.py)；回调入口：[`app/api/auth.py`](../app/api/auth.py)；通用字段提取：[`app/services/tokens.py`](../app/services/tokens.py)。
- 当前 Scope 固定为 `advertiser`；授权参数和产品线范围应由 Application/Connector 配置明确化。
- 当前 `auth.py` 依赖回调 `app_id` 查内部记录，需与官方回调参数定义核对，避免把 Application ID、登录用户 ID 和外部广告账户 ID 混用。
- `juliang.py` 会记录包含 `secret` 和 `auth_code` 的请求 payload，并记录完整响应文本；生产日志应脱敏，不得写入密钥、授权码或 Token。
- Access Token 校验使用 `Access-Token` 请求头调用用户信息接口；当前校验结果判断顶层 `code == 0` 且 `message == "OK"`。
- App ID、Secret 和回调地址当前为代码占位配置；规划中的 Connector 只保存协议配置，真实应用凭据由 Application 加密保管。

## 7. 参考资料

- [巨量引擎 OAuth2.0 授权文档（用户提供）](https://open.oceanengine.com/labels/34/docs/1803016515293203?origin=left_nav)
- [巨量引擎官方 Java SDK：OAuth 接口目录](https://github.com/oceanengine/ad_open_sdk_java)
- [AuthMan 巨量引擎适配器](../app/platforms/juliang.py)
