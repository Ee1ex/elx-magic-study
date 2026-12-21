# REQ-028 模型原生视频解析前置确认与路由规则

2026-12-22，LEVEL 1。本轮仅更新 Skill 指引、模板与项目文档，沿用现有脚本协议，不修改运行时代码、不更新本机全局安装、不发布 GitHub、不触碰真实知识库或个人状态。

## 规则变更

- **触发时机**：新会话首次进入本 Skill 时完成前置确认并告知最终视频解析方案；同会话后续视频任务沿用该方案，切换模型／宿主环境或用户更改选择时重新复核。模型是否具备看视频能力随当前会话变化，不写入 `onboarding.json` 当作永久状态。
- **两步前置确认与方案告知**：
  1. **询问模型**：先确认当前运行的模型／宿主环境是否具备原生观看和解析视频的能力（如 Gemini、ChatGPT、6.3 Astra 等，须按当前实际能力如实核对，不猜测）。
  2. **询问用户**：若模型具备看视频能力，询问用户是否需要将模型看视频解析结果与 Agent Reach 读取的视频字幕进行交叉验证（双工具搭配），还是仅用模型看视频；若模型不具备看视频能力，则直接回退到 Agent Reach（及可用 OpenCLI）读取字幕与飞书 CLI 读写知识库的既有链路。
  3. **告知最终方案**：执行前明确向用户说明最终采用的方案（双工具搭配、仅模型看视频，或仅既有工具链路）。
- **Gemini 专属优先级**：使用 Gemini 且具备看视频能力时，尽量先检查该视频在 YouTube 上是否有原视频（核对出处一致性）；有则优先在 YouTube 上解析，没有再利用模型自身看视频能力从原网站观看。
- **脚本协议兼容**：沿用现有 `source-content --coverage partial|full_text|transcript`，通过 `--note` 和来源笔记「获取日期与覆盖」写明最终采用方案、是否改走 YouTube 原视频、交叉验证情况与未覆盖边界。

## 修改文件

- Skill 指引与模板：`skills/elx-magic-study/SKILL.md`、`references/reading-tools.md`、`references/capture-ingest.md`、`references/feature-tour.md`、`references/research.md`、`assets/templates/source-note.md`、`assets/templates/library-home.md`。
- 项目文档：`docs/SPEC.md`、`docs/requirements/LEDGER.md`、`docs/progress/LEDGER.md`、`docs/progress/PROG-023-video-parsing-strategy.md`、`DOCUMENT_MAP.md`、`README.md`（仅文字）、`docs/elx-level/STATUS.md`、`.elx-level/state.json`。

## 验证结果

| 检查 | 结果 |
| --- | --- |
| CLI 与 MCP 回归（`node --test --test-concurrency=1`） | 122/122 通过，0 失败 |
| Skill frontmatter 与内部本地 Markdown 链接 | 全部通过，无失效链接 |
| 本次修改文档的本地链接与 JSON 核对 | 14 份修改／新增 Markdown 文件共 256 处本地链接全部通过，`.elx-level/state.json` JSON 校验通过 |

说明：本轮仅在仓库内完成指引与文档更新，尚未同步到本机已安装 Skill 副本，也未执行跨真实模型（Gemini / ChatGPT / 6.3 Astra）的在线视频实测；实测与安装／发布另按当次确认办理。
