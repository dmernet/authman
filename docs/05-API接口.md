# 05 API 接口

服务基于 FastAPI，启动后可在 `/docs` 查看 Swagger 交互文档。所有接口**当前均无鉴权**（含 `/admin`），只应在可信网络内使用。

## 接口清单

| 方法 | 路径 | 标签 | 用途 |
|---|---|---|---|
| `GET` | `/get` | public | 返回 `Tokens` 表全部数据 |
| `POST` | `/refresh/{token_id}` | public | 强制刷新指定 id 的 token |
| `GET` | `/check/now` | public | 立即触发一轮巡检 |
| `GET` | `/auth/{platform}` | auth | OAuth 授权入口与回调处理 |
| `GET` | `/docs` | — | Swagger UI |
| `GET` | `/openapi.json` | — | OpenAPI 规范 |
| `GET` | `/admin` | — | SQLAdmin 管理后台（无认证） |

---

## 1. `GET /get`

返回数据库中全部 token 记录。

- **请求参数**：无
- **成功响应** `200`：

```json
{
  "count": 2,
  "data": [
    {
      "id": 1,
      "platform": "baidu",
      "userId": "12345678",
      "userName": "example",
      "password": "plain-password",
      "appId": "app-xxx",
      "secretKey": "sec-xxx",
      "accessToken": "token-xxx",
      "refreshToken": "refresh-xxx",
      "accessTokenExpireTime": "2026-12-11T09:30:00",
      "refreshTokenExpireTime": null,
      "createAt": "2026-12-10T08:00:00",
      "updateAt": "2026-12-11T07:30:00"
    }
  ]
}
```

> ⚠️ 返回**全部字段**，包含 `password`、`secretKey`、`accessToken`、`refreshToken` 明文。调用方需自行保证传输与存储安全。

示例：

```bash
curl http://127.0.0.1:8000/get
```

实现：`app/api/public.py` → `list_tokens()` → `token_to_dict()`。

---

## 2. `POST /refresh/{token_id}`

强制刷新指定记录，忽略巡检的"临期"与"有效性"判定。

- **路径参数**：`token_id`（int）— 记录的 `id`
- **成功响应** `200`：

```json
{ "ok": true, "id": 1 }
```

`ok` 为 `false` 表示刷新失败（平台未注册、无 refreshToken、接口报错等），具体原因看服务日志。

- **失败响应** `404`：`token not found`（找不到该 id）

示例：

```bash
curl -X POST http://127.0.0.1:8000/refresh/1
```

实现：`app/api/public.py` → `refresh_token_row()`。

---

## 3. `GET /check/now`

同步触发一轮完整巡检，不等下一个 10 分钟周期。巡检逻辑见 [04 操作流程 · 流程二](04-操作流程.md#流程二定时巡检自动刷新)。

- **请求参数**：无
- **成功响应** `200`：

```json
{ "ok": true }
```

> 该接口返回的是"巡检已执行完"，不代表每条 token 都刷新成功；单条失败只记日志，不影响此处的 `ok`。巡检过程打印日志 `========== 巡检完成：N 条，刷新 M 条 ==========`。

示例：

```bash
curl http://127.0.0.1:8000/check/now
```

实现：`app/api/public.py` → `scheduled_check()`。

---

## 4. `GET /auth/{platform}`

OAuth 授权入口与回调，**一个接口承担两个职责**：没带 code 时跳授权页，带了 code 时换取 token 入库。

- **路径参数** `platform` — 平台 key，必须在 `PLATFORM_REGISTRY` 中：`baidu`、`xiaohongshu`、`qihoo`、`juliang`。未知平台返回 `404`：

```json
{ "detail": "未知平台: xxx" }
```

### 查询参数

接口用一个函数兼容了多个平台的回调参数命名差异：

| 参数 | 用途 | 适用平台 |
|---|---|---|
| `code` | 通用授权码 | xiaohongshu、juliang、qihoo |
| `authCode` | 百度把 code 叫 authCode | baidu |
| `auth_code` | 小红书另一种命名 | xiaohongshu |
| `state` | 透传给平台；小红书/360 用它传 `appId` | 全部 |
| `appId` | 百度回调带的 appId | baidu |
| `app_id` | 巨量回调带的 appId | juliang |
| `userId` | 百度回调带的账号 id | baidu |
| `timestamp` / `signature` | 百度签名相关（当前**未校验** signature） | baidu |
| `error` / `error_description` | 平台授权失败时回传 | 全部 |

### 三种响应分支

**① 平台返回错误**（带 `error`）→ `400`：

```json
{
  "ok": false,
  "platform": "baidu",
  "error": "access_denied",
  "desc": "user denied access"
}
```

**② 未带 code**（首次发起授权）→ `302 Redirect` 到平台授权页。例如：

```
/auth/baidu → https://u.baidu.com/oauth/page/index?platformId=...&appId=...&scope=...&state=authman&callback=...
```

**③ 带 code**（平台回调）→ 换取 token 并入库，`200`：

```json
{
  "ok": true,
  "platform": "baidu",
  "saved": {
    "id": 1,
    "platform": "baidu",
    "userId": "12345678",
    "accessToken": "token-xxx",
    "accessTokenExpireTime": "2026-12-11T09:30:00"
  }
}
```

换取失败返回 `500`：`{"detail": "换取 token 失败: ..."}`，完整异常见日志 `exchange_code 失败`。

### 各平台的参数映射

| 平台 | `appId` 来源 | `userId` 来源 | 凭据补齐 |
|---|---|---|---|
| `baidu` | 回调 `appId` | 回调 `userId`（必填，换取时转 int） | `secretKey` 从库按 `platform+appId` 查 |
| `xiaohongshu` | `state` | 从库按 `platform+appId` 查 | 同上 |
| `juliang` | 回调 `app_id` | 从库按 `platform+appId` 查 | 同上 |
| `qihoo` | `state` | 从库按 `platform+appId` 查 | 额外带出 `userName` + `password` |

> 入库判重：`platform + userId`（优先用平台返回的 userId，缺失时用回调参数兜底）。命中则更新，未命中则新增。

示例（模拟百度回调）：

```bash
curl "http://127.0.0.1:8000/auth/baidu?authCode=CODE&userId=12345678&appId=app-xxx&state=authman"
```

实现：`app/api/auth.py` → `auth_entry()`。

---

## 5. `/admin`

SQLAdmin 管理后台，挂在 `ADMIN_BASE_URL`（默认 `/admin`）。

- 基于 `Token` 模型生成增删改查界面。
- 列表可搜索/排序字段：`platform`、`userId`、`userName`、`appId`。
- `can_create` / `can_edit` / `can_delete` 全部为 `True`。
- 认证后端为 `NoAuthBackend`：`login`、`logout`、`authenticate` 都直接返回 `True`，**无需登录**。

> 对外暴露前必须加认证或置于反向代理之后。

---

## 接口与代码对照

| 接口 | 实现文件 | 关键函数 |
|---|---|---|
| `/get` | `app/api/public.py` | `get_all` → `list_tokens` → `token_to_dict` |
| `/refresh/{id}` | `app/api/public.py` | `manual_refresh` → `refresh_token_row` |
| `/check/now` | `app/api/public.py` | `check_now` → `scheduled_check` |
| `/auth/{platform}` | `app/api/auth.py` | `auth_entry` → 适配器 `get_auth_url` / `exchange_code` → `extract_token_fields` |
| `/admin` | `app/admin.py` | `setup_admin` → `TokenAdmin` |
