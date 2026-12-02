# VIctory 贡献纪念

这是我参与 `Marvisak/VIctory` 的一次文档贡献记录。这次从公开认领开始，经过提交 PR、回应审阅和验证改动。

![GitHub PR #3240 的历史截图，显示两笔提交和审阅记录](screenshots/01-github-pr-3240.png)

## 我改了什么

Windows 构建说明建议把 `CARGO_TARGET_DIR` 设为较短的路径，但后续示例仍从默认的 `target\release` 找 `victory.exe`。我更新了示例，让它按当前的输出目录找到正式版，也补上了诊断版的输出路径。

审阅者 Desamodeth 用合成路径测试后发现，游戏文件路径中有空格时，PowerShell 会把参数拆开。我采纳了他的建议，给两个示例中的文件路径加上双引号。

| 提交 | 内容 |
| --- | --- |
| `9a8a4cdc8fac0c4af246f7e5f750ad5b5e38163b` | 正式版示例读取 `CARGO_TARGET_DIR`，诊断版说明跟随同一目录 |
| `81924691d1abe195f0157ef1c1617d0a16c7c91d` | 采纳审阅建议，给示例中的文件路径加引号 |

## 怎样验证

- 用默认目录、指定目录和含空格的目录检查了正式版的路径解析，并对照 `Cargo.toml` 核对诊断版说明。
- 用合成路径在 Windows PowerShell 5.1 和 PowerShell 7.6 分别验证了两条命令的参数传递。修正前，含空格的路径会被拆开。修正后，两条命令收到的参数都完整。
- 原 PR 的 Windows CI 通过。社区成员也对第二笔提交进行了独立测试，报告 866 项通过、0 项失败，另有跳过和忽略的测试。 [独立测试报告的原始链接](https://github.com/Marvisak/VIctory/pull/3240#issuecomment-7229960818)

OpenAI Codex 协助了调查、文档修改、验证和 PR 草稿。

## 时间线

| 日期（北京时间） | 进展 |
| --- | --- |
| 2026-11-26 | 以 `Linshi7766` 发出 [GitHub PR #3240](https://github.com/Marvisak/VIctory/pull/3240)，认领号 `NEW-457` |
| 2026-11-27 | 收到一条批准，提交引号修正，处理对应的审阅讨论 |
| 2026-12-02 | GitHub 按 DMCA 通知封锁原仓和 Fork 网络。原 PR 最后一次可核验时仍开放。归档时，Greyfinch 上的导入 PR 同样显示开放 |

[Greyfinch 导入记录 #3238](https://gf.openbay.app/Marvisak/VIctory/pulls/3238) · [GitHub 发布的 DMCA 通知](https://github.com/github/dmca/blob/master/2026/12/2026-12-01-take-two-6.md)

## 截图

| 截图 | 记录 |
| --- | --- |
| [GitHub PR #3240](screenshots/01-github-pr-3240.png) | PR 标题、提交、审阅和说明 |
| [GitHub 仓库不可用](screenshots/02-github-repo-disabled.png) | 原仓的 GitHub 下架提示 |
| [DMCA 通知理由](screenshots/03-dmca-notice-basis.png) | GitHub 公示的通知正文片段，含浏览器译文 |
| [DMCA 通知声明](screenshots/04-dmca-notice-statement.png) | 通知末尾的请求与声明，含浏览器译文 |
| [PortWatch VI 历史榜单](screenshots/05-portwatch-belobug.png) | 当时榜单上的 Belobug AMD 分支。记录的是第三方评估的历史快照 |

本仓库存放贡献说明和截图。
