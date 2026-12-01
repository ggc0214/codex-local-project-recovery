# Codex 本地项目恢复

切换 Codex 账号后，如果本地项目目录仍在，但侧栏里的项目消失了，可以用这个技能恢复项目入口，并按可核验的原始归属，将当前账号可见的旧聊天归回对应项目。

## 安装

1. 下载或克隆本仓库。
2. 将完整的 `codex-local-project-recovery` 目录放到用户技能目录 `~/.codex/skills/` 下。如果设置了 `CODEX_HOME`，使用该目录下的 `skills/`。保留 `SKILL.md`、`agents/` 和 `references/`。
3. 在 Codex 桌面端确认可以选择 `codex-local-project-recovery` 技能。

## 使用

在 Codex 聊天中输入，按实际情况替换项目名和路径：

> $codex-local-project-recovery 切换账号后，侧栏里的「采购工具」项目消失了，本地目录 `D:\采购工具` 还在。请恢复项目入口，并将当前账号可见的旧聊天归回原项目。

技能会核对本地目录、历史项目和聊天归属，优先使用客户端支持的接口。如果确需离线合并配置，会先备份，再提示你完全退出 Codex，恢复后重新打开并核对侧栏和聊天归属。

## 如何确认结果

以当前账号在客户端实际显示的项目和聊天归属为准。结果会列出已恢复数量和未解决项；如进行了离线合并，还会提供备份位置和回滚方式。当前账号不可见的旧聊天需通过原账号访问，ChatGPT 云项目走正常授权流程。

技能入口见 [SKILL.md](SKILL.md)，本地状态核对和回滚细节见 [references/local-state.md](references/local-state.md)。
