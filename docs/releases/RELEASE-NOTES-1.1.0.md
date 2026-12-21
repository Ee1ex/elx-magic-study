# 魔法书屋 1.1.0 · 模型原生看视频前置确认与收藏资源核验

本版本包含 REQ-028（模型原生看视频前置确认与路由指引）与 REQ-025（收藏理由保留检索、外部快照直读及图文资源工作台核验），并保持默认 Skill＋CLI、MCP 按需启用的入口边界。

- **视频解析前置确认与方案路由（REQ-028）**：新会话首次进入 Skill 前（及切换模型或执行视频解析前复核），先确认当前模型／宿主是否具备直接看视频与解析视频的能力（如 Gemini、ChatGPT、6.3 Astra 等）；具备时询问用户是否与 Agent Reach 读取的视频字幕交叉验证，并明确告知最终采用的方案（双工具搭配、仅模型看视频，或无能力时回退到 Agent Reach 字幕＋飞书 CLI）。使用 Gemini 时尽量先检查该视频在 YouTube 上是否有原视频，有则优先在 YouTube 解析，无则从原网站观看。
- **收藏备注、外部快照与图文核验（REQ-025）**：`captureNote` 跨正文版本保留并可检索，空正文标题独立召回；外链直读本地带采集时间的快照；工作台通过 `asset-receipt` 逐项追踪正文、图片与 PDF 核验进度。
- **版本与协议兼容**：统一项目、Skill、CLI 与本地 MCP 版本为 1.1.0；沿用现有 `source-content` 覆盖协议并在 `--note` 写清视频解析方案与边界，模型能力不写入 `onboarding.json`；默认 Skill＋CLI 与 MCP 批准／恢复机制不变。

验证：CLI 与 MCP 回归 122/122、文件转换测试 7/7、独立 MCP 1.1.0 副本 5/5、Skill frontmatter 与本地 Markdown 链接校验全部通过；Skill ZIP（48 文件）与 MCP ZIP（2501 文件）CRC 与逐成员字节比对一致。跨真实模型（Gemini / ChatGPT / 6.3 Astra）在线视频实测及各客户端视觉布局仍待对应环境反馈。

下载：`elx-magic-study-skill-v1.1.0.zip` 为完整 Skill；`elx-magic-study-mcp-v1.1.0.zip` 为可选独立 MCP 服务及同版 Skill；`SHA256SUMS-v1.1.0` 包含两个包的 SHA-256 摘要。运行前提仍为 Node.js 22+、已授权 `lark-cli` 与宿主模型，保留原有个人状态；普通 Skill 用户无需安装 MCP 包。
