# Changelog

## 0.1.34 — 2026-12-13

- 补充来源、商标与第三方 SDK 归属说明：新增 `NOTICE`，在 `LICENSE` 保留上游版权并加入本仓库版权，README 增加中英文归属与免责声明。
- `package.json` 增加 `author`、`homepage`、`bugs`，安装源为 `github:smrsmr/magpie-raccoon-auth`。

## 0.1.33 — 2026-12-13

- 每日积分改为先尝试自动领取：签到与「领取每日积分」按钮都会调用 `daily-claim/prepare` 和 `daily-claim`（不带 `captcha_param`）；服务端接受时直接到账。
- 服务端要求验证码时立即停止，不生成/伪造/复用验证码；按钮回退到小浣熊的 `/work/auth/token` 交接页，只携带 access token，打开后免登录进入领取页。
- Usage 卡片在读取余额时同步 `daily_point_claim`（5 分钟缓存），可领取时立即显示按钮；已领取或当天 `daily_grant` 已入账时撤掉按钮。
- 新增领取、回退 URL、状态缓存相关测试。
- 实测：`daily-claim` 要求非空 `captcha_param`，不带或传空会返回 `HTTP 400 code 100000 request_body_error`；当前自动领取会失败并回退到 token 领取页。

## 0.1.32 — 2026-12-13

- 从 `magpie-community/plugins` 的 `packages/raccoon` 同步的插件目录快照。
- 目录结构调整为独立插件仓库布局：测试移入 `tests/`，补充 `LICENSE`、`icon.png`、`registry-entry.json`、`.github/workflows/regression.yml`。
