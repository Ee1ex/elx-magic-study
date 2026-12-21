# 1.1.0 发布回执

北京时间 2026-12-22，用户确认发布 1.1.0 清单后执行完成。[正式 Release](https://github.com/Ee1ex/elx-magic-study/releases/tag/v1.1.0) 非草稿、非预发布，发布时间 `2026-12-21T17:04:02Z`。

`main` 从 `b37e57879a15378080082f1a75f95ef77edae688` 快进至 `768243f17a8adfad4a4aa4eadcbe3f3bfaadb058`（含 REQ-028 提交 `bc5f90e` 与 `chore(release): v1.1.0` 提交 `768243f`），注释 Tag `v1.1.0`（对象 `cdb378b72a2da2c558bcccd969108a5a2cf85e8e`）剥离目标为同一提交 `768243f17a8adfad4a4aa4eadcbe3f3bfaadb058`。本轮收尾提交仅补发布事实与 ELX Level 完成状态，Tag 保持不变。全程按已确认清单使用 `git`／`gh`，没有强推或历史改写。

| 附件 | 字节 | 下载回读 SHA256 |
|---|---:|---|
| elx-magic-study-skill-v1.1.0.zip | 164418 | 18cf738e36e7a2eb7356257a929548c2e0297c46d0fde52be2baad865d7adb98 |
| elx-magic-study-mcp-v1.1.0.zip | 6257783 | 7caf5d4aa9df0a3840bc4d8c0172fa7c66354ec3f806389fe57d9efb65da3908 |
| SHA256SUMS-v1.1.0 | 196 | 283cc6bdf020234bd850d658d25e814080afc4e3e6adf09db7bcff1758c7e467 |

三个附件均已从 GitHub Release 下载回读，与本地发布件字节及 SHA-256 完全一致。发布前 ELX Level `verify` 通过 CLI／MCP 回归 122/122、文件转换测试 7/7、独立 MCP 1.1.0 副本 5/5，48/2501 个包成员与源码逐字节核对一致，详见 [包、安装与发布清单](PACKAGE-1.1.0.md)。

本机已在准备阶段完成备份升级：Codex Skill（`~/.codex/skills/elx-magic-study`）与 Antigravity 插件目录（`~/.gemini/config/plugins/codex-skills/skills/elx-magic-study`）各 48 文件 SHA-256 核验一致、CLI `help` 返回 `1.1.0`；本地独立 MCP 1.1.0（`~/.local/share/elx-magic-study/1.1.0`）2501 文件核验一致、5/5 协议测试通过；旧 `1.0.2` 副本移存备份、旧版 MCP 与 Codex 配置保留；个人状态 `~/.elx-library` 508 文件摘要前后一致。未修改真实飞书内容、权限或账号设置。

未验证边界保留：跨真实模型（Gemini / ChatGPT / 6.3 Astra）在线视频观看与交叉验证实测、各客户端视觉布局仍待对应环境验收，不把发布成功当作全平台在线实测通过。
