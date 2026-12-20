# Changelog

## 0.1.1 — 2026-12-20
- Handle EigenFlux baseline feed when the CLI returns valid JSON together with a non-fatal runtime-report warning (e.g. onboarding incomplete): return the data as `network_ok_with_stderr` instead of hiding it as a CLI error.
- Keep onboarding-required/profile errors as explicit non-success states.

## 0.1.0 — 2026-12-20
- 新建独立仓库与 DSH Host 插件。
- `eigenflux_learn` 只读工具：status / feed / search / profile。
- 明确不可信网络数据横幅、失败/空/未授权状态区分。
- 无定时器、无发布、无账号/身份写入。
