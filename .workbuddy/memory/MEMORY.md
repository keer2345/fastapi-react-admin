# fastapi-react-admin 前端项目长期记忆

## 前后端配对（2026-11-24 用户明确声明，最高优先级）
- **本仓库只作为前端使用**：`/mnt/disk/samsung250g/workspace/python/fastapi/capybara/fastapi-react-admin`。
- **对应后端**：`/home/keer/workspace/python/fastapi/capybara/capybara`（独立 FBA 仓库；FastAPI + SQLAlchemy 2.1 + Redis + PostgreSQL；`FASTAPI_TITLE='capybara'`）。
- ⚠️ 本仓库自带的 `apps/api` 是 fastapi-react-admin 的 FBA fork（含 workflow / notice / notification / sms / open / ai 等插件），**不是**指定后端；两者是不同仓库、不同功能面。
- ⚠️ 用户此前的 `capybara-react`（gitee `keer2345/capybara-react`）和更早的 `fastapi-best-architecture-ui` 均已被本声明取代；后端记忆里 2026-11-19 写的「对应前端已改为 capybara-react」已过时。

## 联调要点（阅读两仓库后整理，待实测）
- 前端浏览器 API 基址：编译期 `VITE_API_BASE`，未设置回落 `http://127.0.0.1:8088`（`packages/platform/src/api-client/base-url.ts`）；web dev 端口固定 8888（`apps/web/vite.config.ts` 的 `strictPort`）。
- 后端 dev 默认 CORS `CORS_ALLOWED_ORIGINS = ['*']`（`backend/core/conf.py:213`），改端口需同步前端白名单。
- 契约：`pnpm --filter @admin/api gen:api` 当前从本仓库 `apps/api` 导出 OpenAPI；对接独立后端时需重新生成 / 校对 `packages/api/src/schema.d.ts`。
- 信封约定：后端 `response_base.success()` → `{code:200, msg, data}`，前端 `resolveEnvelope()` 只看 `code === 200` 算成功（HTTP 200 + code 400 是失败）。
- ID 类型：前端硬纪律「所有 ID 都是 string，不要 Number()」（雪花 ID 超 JS 安全整数）；独立后端 `.env.example` 默认 `DATABASE_PK_MODE='autoincrement'`（BIGINT / int）。联调时必须在后端统一为 `snowflake` 或逐项核对类型，避免 ID 精度丢失。
- 功能面差异：前端有审批流 / AI 助手 / 通知公告 / 开放接口等页面，独立后端 `backend/plugin/` 目前只有 config、dict 等业务插件，对应接口可能缺失。
