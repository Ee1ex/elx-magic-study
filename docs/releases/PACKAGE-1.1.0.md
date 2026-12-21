# 1.1.0 包、安装与发布清单

2026-12-22：用户要求按 ELX Level 完成收尾、同步本机 Skill 并准备更新 GitHub。ELX Level `version-bump` 依据自 `v1.0.2` 以来的 `feat` 提交（REQ-025、REQ-028）建议 `minor` 至 `1.1.0`。本地打包、逐成员校验与本机备份升级均已完成；用户随后确认远端清单，GitHub 推送、Tag、Release 与下载回读均已核验通过，见 [发布回执](RELEASE-1.1.0.md)。

| 附件 | 字节 | SHA256 |
|---|---:|---|
| elx-magic-study-skill-v1.1.0.zip | 164418 | 18cf738e36e7a2eb7356257a929548c2e0297c46d0fde52be2baad865d7adb98 |
| elx-magic-study-mcp-v1.1.0.zip | 6257783 | 7caf5d4aa9df0a3840bc4d8c0172fa7c66354ec3f806389fe57d9efb65da3908 |

另附 `SHA256SUMS-v1.1.0`（196 字节，SHA256 `283cc6bdf020234bd850d658d25e814080afc4e3e6adf09db7bcff1758c7e467`）；全部产物位于忽略目录 `artifacts/`。Skill 包 48 文件、MCP 包 2501 文件，CRC 与源码逐字节核对一致。

本机同步结果：旧 `1.0.2` Skill 副本已移存至 `artifacts/package-1.1.0/backups/`（未删除任何旧文件或旧版本），Codex（`~/.codex/skills/elx-magic-study`）与 Antigravity 插件目录（`~/.gemini/config/plugins/codex-skills/skills/elx-magic-study`）各 48 文件逐文件 SHA-256 核验一致，CLI `help` 返回 `1.1.0`；独立 MCP 副本同步至 `~/.local/share/elx-magic-study/1.1.0`（2501 文件核验一致，5/5 协议测试通过），旧版 `1.0.0`/`1.0.1`/`1.0.2` 保留，Codex 配置未改动。个人状态目录 `~/.elx-library` 508 个文件合并摘要 `0c51be28b40f96dd783951d12a06b7dd51cf2b99e48b1c49f0c95a9f595a8632` 前后完全一致。

待确认远端动作：使用本机 `git`/`gh`（账号 `Ee1ex`）快进推送 `Ee1ex/elx-magic-study` 的 `main`（远端预检基线 `b37e57879a15378080082f1a75f95ef77edae688`，无同名 `v1.1.0` Tag／Release），包含 REQ-028 提交 `bc5f90e` 及本次 `1.1.0` 发布准备提交；创建指向该发布准备提交的注释 Tag `v1.1.0` 与正式 Release（非草稿、非预发布），标题「魔法书屋 1.1.0 · 模型原生看视频前置确认与收藏资源核验」，正文见 [发布说明](RELEASE-NOTES-1.1.0.md)，上传上述两个 ZIP 与 `SHA256SUMS-v1.1.0`。回读远端与下载摘要核验一致后，再推送仅记录发布事实的收尾提交，Tag 保持不变。不强推、不改写历史、不删旧包、不修改真实飞书或账号权限。

未验证边界：跨真实模型（Gemini / ChatGPT / 6.3 Astra）在线视频观看与交叉验证实测、各客户端视觉渲染仍待对应环境验收，详见 [PROG-023](../progress/PROG-023-video-parsing-strategy.md) 与 [PROG-020](../progress/PROG-020-capture-retrieval-assets.md)。
