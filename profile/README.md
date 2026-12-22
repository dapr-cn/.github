# Dapr 中国社区

我们把 [Dapr](https://dapr.io) 官方文档翻译成中文，维护社区网站 [cn.dapr.io](https://cn.dapr.io)，翻译流程也整理成了可以复用的 agent skills。

The Chinese Dapr community. We translate the Dapr documentation into Chinese, run [cn.dapr.io](https://cn.dapr.io), and publish the agent skills we use for the translation.

## 从哪里开始

| 想做什么 | 去哪里 |
| --- | --- |
| 读中文文档 | 译文在 Dapr 官方仓库 [dapr/docs-zh](https://github.com/dapr/docs-zh)，每个版本一个分支，例如 `v1.19_content` |
| 看社区网站 | [cn.dapr.io](https://cn.dapr.io)，源码在 [dapr-cn-site](https://github.com/dapr-cn/dapr-cn-site) |
| 参与翻译，或者复用这套流程 | [agent-skills](https://github.com/dapr-cn/agent-skills) |
| 给英文文档提修改 | 用 [fork-docs](https://github.com/dapr-cn/fork-docs)（dapr/docs 的 fork）向上游提 PR |

## 翻译用的 agent skills

[agent-skills](https://github.com/dapr-cn/agent-skills) 里有五个 skill：

- `dapr-docs-translation`：整篇翻译 Markdown/MDX，每个仓库的翻译进度都存下来，中断后可以接着翻。
- `dapr-docs-translate-incremental`：对已经初始化的版本做每日增量翻译。
- `dapr-docs-translation-verify`：发布或提 PR 之前的只读检查。
- `dapr-docs-version-bootstrap`：第一次翻译一个新的 `vX.Y` 版本时用。
- `dapr-docs-upstream-pr`：把译文提交到上游。

## 仓库

- [dapr-cn-site](https://github.com/dapr-cn/dapr-cn-site)：社区网站。
- [agent-skills](https://github.com/dapr-cn/agent-skills)：上面五个翻译 skill。
- [fork-docs](https://github.com/dapr-cn/fork-docs)：dapr/docs 的 fork，用来向上游提 PR。
- [dapr-cn-mono](https://github.com/dapr-cn/dapr-cn-mono)：管理这些仓库的 monorepo，包括仓库清单、同步脚本和 OpenSpec 变更记录。
- [docs](https://github.com/dapr-cn/docs)：早期用 Crowdin 翻译的仓库，现在不再往里写译文，留作历史参考。
- [dapr-cn.github.io](https://github.com/dapr-cn/dapr-cn.github.io)：2021 年的 GitHub Pages 发布结果，已停止更新。
