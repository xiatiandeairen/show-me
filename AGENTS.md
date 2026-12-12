# show-me

看真实产品、定 UI 规格的 skill：用户说要做什么界面，agent 去看成熟产品实际怎么做，交一份每条都能核对依据的规格报告。权威文档：[skills/show-me/SKILL.md](skills/show-me/SKILL.md)（skill 正文），[README.zh-CN.md](README.zh-CN.md)（给人看的介绍和安装）。

## 完成标准

没有自动检查。改了 `skills/show-me/` 后，按 [evals/evals.json](evals/evals.json) 重跑相关场景，对比改前改后的报告，每条 `expect` 都满足才算完成；报告里的数值和截图抽几条回到原产品核对。

## 硬约束

- `skills/show-me/` 只放装给用户的文件，评测放仓库根的 `evals/`（无检查）。
- 仓库是公开的：调研报告和别人产品的截图不进仓库；`assets/` 只放评测题的报告画面，不含第三方图形界面（无检查）。
- SKILL.md 只写通用方法，不限定平台、调研规模或取证工具，不写作者本人的环境（无检查）。
- 隐式调用两处都关：SKILL.md 的 `disable-model-invocation: true`、`agents/openai.yaml` 的 `allow_implicit_invocation: false`（无检查）。

## 先问人

- 改 `skills/show-me/`：先复制一份改前的目录，改完重跑至少 2 条相关场景对比；skill 按 README 的安装方式经软链装进 `~/.claude/skills/`、`~/.agents/skills/`，改动保存后，新会话就会用到。
- 改证据分档的名字或含义：SKILL.md、两份 README 和用户已有的报告都在用。

## 做什么读什么

| 任务 | 读 |
| --- | --- |
| 改调研步骤、证据规则、报告要求 | skills/show-me/SKILL.md |
| 加或改场景 | evals/evals.json |
| Codex 下的显示名和隐式调用 | skills/show-me/agents/openai.yaml |
| 改 README | README.md、README.zh-CN.md 两份一起改 |

## 坑

- 跑场景时测试者读到了 `evals.json` 里的 `expect`：结果不算独立；只给它 SKILL.md 和 `turns` 里的那句话。
- 在本仓库目录里跑场景：截图工具遇到相对路径，会把图存进源码目录。把 `evals/files/` 复制到临时目录，在副本里跑，跑完用 `git status` 看有没有多出文件。
- `assets/` 的两张图来自 SM3 场景的报告：报告的版式变了，两份 README 的图和图注跟着换。
