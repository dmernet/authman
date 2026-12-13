# 百度营销 OAuth 接入说明

本文说明百度营销 OAuth 授权码流程，以及当前 AuthMan `BaiduPlatform` 的适配行为。平台后台配置、平台文档版本和应用权限可能影响实际授权参数；上线前应以应用详情中生成的授权链接及百度最新文档复核。

## 1. 流程概览

```text
AuthMan 生成授权链接
  → 百度营销授权页
  → 回调携带 authCode、userId 等参数
  → AuthMan 校验/关联授权请求
  → POST accessToken（JSON）
  → 保存 Token 与外部账户标识
```

该流程仍然是授权码模式，但回调授权码字段叫 `authCode`，而非常见的 `code`；换取 Token 时还要求回调提供的 `userId`，请求体使用百度定义的 `appId`、`secretKey`、`grantType` 等字段。

## 2. 端点与参数

| 用途 | 当前 AuthMan 配置 |
|---|---|
| 授权页 | `https://u.baidu.com/oauth/page/index` |
| 换取 Token | `https://u.baidu.com/oauth/accessToken` |
| 刷新 Token | `https://u.baidu.com/oauth/refreshToken` |
| 回调 | Application 登记的回调地址；仓库示例为 `/auth/baidu` |

### 授权请求

当前适配器构造以下 query 参数：

| 参数 | 值/来源 | 说明 |
|---|---|---|
| `platformId` | 平台固定值 `4960345965958561794` | 由当前代码常量提供；应以百度应用管理页面要求为准。 |
| `appId` | 百度营销应用 App ID | 应用凭据。 |
| `scope` | 当前代码固定为 `1007690` | 注释建议从应用管理页生成的授权链接复制；不同 API 权限可能要求调整。 |
| `state` | 授权会话参数 | 应由 AuthMan 生成随机、一次性值，并在回调校验。 |
| `callback` | 回调 URI | 当前适配器把它作为 `callback` 参数发送，而不是 `redirect_uri`。 |

实际 URL 形态：

```text
https://u.baidu.com/oauth/page/index
  ?platformId={platformId}
  &appId={appId}
  &scope={scope}
  &state={state}
  &callback={callback_url}
```

各值须进行 URL 编码。尤其 `callback` 不应手工拼接未经编码的 URL。

### 回调参数

当前 AuthMan 回调端点可接收：

| 参数 | 用途 |
|---|---|
| `authCode` | 一次性授权码；代码用它作为 `exchange_code(code=...)` 的输入。 |
| `userId` | 授权的百度营销用户/账户 ID；换 Token 时转成整数并发送。 |
| `appId` | 用于定位应用凭据。 |
| `state` | 授权发起时传入的状态值。 |
| `timestamp`、`signature` | 百度回调可能提供的签名相关字段；当前回调签名尚未校验。 |
| `error`、`error_description` | 授权失败信息。 |

**安全要求：**`state` 需要服务端短时保存、一次性消费，并绑定发起授权的 Application。`timestamp` / `signature` 在当前代码中虽然可接收，但不能据此认为已经完成签名验证；是否需要校验及其算法须依据百度当前文档确认。

## 3. 使用授权码换取 Token

当前请求为 HTTPS `POST`，`Content-Type: application/json`，请求体：

```json
{
  "appId": "<应用 App ID>",
  "authCode": "<回调 authCode>",
  "secretKey": "<应用 Secret Key>",
  "grantType": "auth_code",
  "userId": 123456
}
```

适配器要求 `userId` 存在；缺少时直接失败。HTTP 状态成功后，还要求 JSON 顶层 `code == 0`，否则视为业务失败。当前代码把百度响应原样交给 Token 字段提取器；提取器可从根对象或 `data` 对象读取令牌字段。

建议字段映射：

| AuthMan 标准字段 | 百度响应字段候选 |
|---|---|
| Access Token | `access_token` / `accessToken`（按实际响应结构确认） |
| Refresh Token | `refresh_token` / `refreshToken` |
| Access Token 有效期 | `access_token_expires_in` / `expires_in` |
| Refresh Token 有效期 | `refresh_token_expires_in` |
| 外部用户 ID | `userId` / `user_id`；回调 `userId` 可作为兜底 |

字段名及嵌套层级应以当前百度接口响应为准；不要只因 AuthMan 通用提取器支持某字段，就假设百度必定返回该字段。

## 4. 刷新 Token

当前请求为 HTTPS `POST` JSON：

```json
{
  "appId": "<应用 App ID>",
  "secretKey": "<应用 Secret Key>",
  "refreshToken": "<当前 Refresh Token>",
  "userId": 123456
}
```

`userId` 同样必需。适配器校验 HTTP 状态和业务 `code == 0`；刷新成功后由通用 Token 处理器提取新令牌和到期信息。若平台响应未提供新的 Refresh Token，应按平台契约保留旧值还是要求重新授权，不得意外清空有效令牌。

## 5. 当前 AuthMan 实现注意事项

- 适配器路径：[`app/platforms/baidu.py`](../app/platforms/baidu.py)；回调入口：[`app/api/auth.py`](../app/api/auth.py)；通用字段提取：[`app/services/tokens.py`](../app/services/tokens.py)。
- 当前授权范围在代码中是固定值，尚未从 Application 动态读取。
- 回调包含 `timestamp` / `signature` 参数，但当前适配未验证签名。
- `baidu.py` 会记录原始响应文本；真实响应可能含 Token，生产日志必须先脱敏。
- App ID、Secret Key 和回调地址目前是代码配置项/占位值；规划中的 OAuth Connector 应把协议映射与 Application 的真实凭据分开保存。
- 百度 Token 响应的业务账户选择、响应字段名和有效期，须用目标应用及目标账户实际联调确认。

## 6. 参考资料

- [百度营销商业开发者中心：OAuth 授权文档](https://dev2.baidu.com/content?sceneType=0&pageId=100441&nodeId=421&subhead=)
- [AuthMan 百度营销适配器](../app/platforms/baidu.py)
