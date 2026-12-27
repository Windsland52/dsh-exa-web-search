# 更新日志

[English](CHANGELOG.en.md)

本项目的所有重要变更都记录在这里。

格式参考 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循
[语义化版本](https://semver.org/lang/zh-CN/)。

## [未发布]

## [0.3.0] - 2026-12-27

### 新增

- **支持 dsh 0.4.x。** `engines.dsh` 与 `dsh-launch-environment` / `dsh-web` 的 peer 范围新增
  `>=0.4.0-rc.1 <0.5.0-0`；0.2.x / 0.3.x 仍然兼容。开发依赖对齐 `0.4.0-rc.1`，
  `@deepseek-ai/schemastery` 对齐 `~3.21.0`。0.4.0-rc.1 仍导出所用的 provider、环境与
  设置页接口，业务代码无需改动。

## [0.2.1] - 2026-12-22

### 修复

- 匿名通道按 JSON-RPC 请求 ID 匹配响应，避免 SSE 通知或其他请求的响应遮住搜索结果。
- 排队中的搜索支持立即取消，并移除等待项和取消监听器。
- 带 Key 通道保留 HTTP 状态码，仅将 401 识别为凭据无效，避免根据错误消息误判。
- 匿名通道在重试、降级或报错前释放非成功响应的响应体。
- 移除回归测试的 `knownBug` 豁免，任何测试失败都会阻止 CI 和发布；补充 7 项回归测试。

## [0.2.0] - 2026-12-13

### 新增

- **支持 dsh 0.3.x。** `engines.dsh` 与 peer 范围新增 `>=0.3.0-rc.1 <0.4.0-0`；0.2.x 仍然兼容，同一份
  代码可运行在 0.2 / 0.3 两条线上。
- **内置带 Key 的 Exa REST 实现。** 不再依赖 `@deepseek-ai/dsh-web-search-exa`（它把 `dsh-web` /
  `dsh-launch-environment` 的 peer 锁死在精确版本，上游不跟进会让整条新 dsh 线无法安装）。现在把它的
  `ExaSearchProvider`（MIT）vendor 进 `lib/exa-keyed.js`，行为逐字节保持一致。

### 变更

- 行为不变：匿名通道与带 Key 通道的映射规则、错误码均保持原样。

## [0.1.0] - 2026-11-13

首次发布。

### 新增

- **以 `exa` 为 id 的双通道 provider。** 有 Key 时委托官方
  `@deepseek-ai/dsh-web-search-exa` 的 REST 实现；没有 Key 时走 Exa 托管的 MCP
  端点，不需要任何凭据。`mode` 可以强制走其中一条。
- **装上即默认，卸载无残留。** bundle patch 把 `web` 这一行的搜索源设为 `exa`，
  不用改任何设置；卸载时补丁随之移除。用户自己的配置优先级仍然更高。
- **Exa 的全部七种检索类型**，含速度预设：`auto`、`keyword`、`neural`、`lite`、
  `deep-lite`、`deep`、`deep-reasoning`。
- **两级设置页。** 插件页卡片只放 API Key；行详情页放完整字段——模式、接口地址、
  检索类型——每个取值都有一句说明和 Exa 文档链接。
- **中英文档**，跟随宿主的界面语言切换；卡片字典覆盖八种语言。
- **provider 显示名与选择说明**，供支持这两个字段的宿主使用（`dsh-web`
  0.2.2-rc.3 及以后）；更早的版本会忽略它们。

### 说明

- 带 Key 通道遇到被拒的 Key 时直接报 `INVALID_CREDENTIAL`，不会退回免 Key 通道，
  这样失效的 Key 能被看见，而不是被静默掩盖。
- 免 Key 通道是共享的公共端点：同时最多跑两个查询，超出的排队并重试一次，
  量大时会被限流。
