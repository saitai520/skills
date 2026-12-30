## What it does

`setup-matt-pocock-skills` 回答关于一个仓库的三个问题：issue 存放在哪、triage 标签叫什么名字、领域文档放在哪里。它把答案记录成 `docs/agents/` 下的 markdown 文件。

这些文件是仓库之间唯一会变的东西。技能本身在任何地方都完全相同。它们在运行时读取 `docs/agents/issue-tracker.md` 并照着执行。这就是为什么这套技能不绑定 GitHub，也为什么你永远不需要编辑技能文件来把它指向另一个跟踪器。用"link the skills to a custom issue tracker"来调用它，能对接任何你可以程序化连接的东西，不需要改动任何技能。

它是一个 prompt 驱动的技能，不是确定性脚本。它读取你的 `git remote`、`CLAUDE.md` 和 `GLOSSARY.md`，提出它发现的结论，并在写入任何内容之前等你确认。

## When to reach for it

你输入 `/setup-matt-pocock-skills` 来调用它；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自行使用它。它的元数据刻意把它标为不可被模型调用，所以没有任何其他技能能替你触发它。

每个仓库用一次，在任何其他 engineering 技能首次使用之前。如果 [triage](https://aihero.dev/skills-triage)、[to-spec](https://aihero.dev/skills-to-spec)、[to-tickets](https://aihero.dev/skills-to-tickets) 或 [wayfinder](https://aihero.dev/skills-wayfinder) 开始猜你的 issue 去哪了，或者应用了你的跟踪器里不存在的标签，那就是这个仓库还没有做过 setup。你可以在项目进行到一半的仓库里运行它。技能读取已有的内容，所以不会丢失任何先前的工作。

## Prerequisites

它写入你运行它的那个仓库：

| 它写入什么 | 位置 |
| --- | --- |
| `issue-tracker.md` | `docs/agents/` |
| `domain.md` | `docs/agents/` |
| `triage-labels.md` | `docs/agents/`，仅当 `triage` 技能已安装时 |
| 一个 `## Agent skills` 块 | `CLAUDE.md` 或 `AGENTS.md` 中已存在的那一个 |

所有这些都以 markdown 形式提交。没有用户级或全局模式。配置放在仓库里，所以每个仓库都有自己的一份。

## The three decisions

每个决策都以推荐答案开场，并跳过它的探索已经回答过的问题。大多数运行只需要两次确认。

| 决策 | 它提议什么 | 什么时候问 |
| --- | --- | --- |
| **Issue tracker** | 与你的 `git remote` 匹配的那个 | 总是问，因为这是唯一真正的选择 |
| **Triage labels** | 保留五个规范名（`needs-triage`、`needs-info`、`ready-for-agent`、`ready-for-human`、`wontfix`） | 仅当 `triage` 技能已安装时 |
| **Domain docs** | 单一 context：根目录一份 `GLOSSARY.md` 加 `docs/adr/` | 仅当它发现多个 bounded context 时，那时它会提供多 context 的 `GLOSSARY-MAP.md` |

跟踪器选项：

| 选项 | issue 存放在哪 | 需要 |
| --- | --- | --- |
| **GitHub** | 仓库的 GitHub Issues | `gh` CLI |
| **GitLab** | 仓库的 GitLab Issues | `glab` CLI |
| **Local markdown** | 本仓库 `.scratch/<feature>/` 下的文件 | 什么都不需要，连 remote 都不用 |
| **Other** | 你指定的任何地方 | 由你写一段描述工作流程的文字 |

前三个作为模板随技能发布，开箱即用。Local markdown 是一个完整选项，不是兜底。这个技能支持没有 remote 的个人项目。一个注意事项：如果你在用 GitHub，就不要用 local markdown。它们是互斥选项，选一个。

"Other"也是完整选项。Jira、Linear、Azure DevOps 和 Beads 都是这么运作的。你描述工作流程，技能把你的文字记录进 `docs/agents/issue-tracker.md`，下游技能照着文字执行。用户已经这样做过：一个基于 [MCP](https://www.aihero.dev/ai-coding-dictionary/mcp) 的 Jira 变体、一个形似 `gh` 的 Gitea CLI、一个手工搭建的本地看板。

## Common questions

**我必须用 GitHub 吗？**

不用。GitHub、GitLab 和 `.scratch/` 下的 local markdown 都有现成模板，其他任何东西都能通过"other"路径接入。这是被问得最多的问题，措辞大致是这些："hard locked to github"、"can I use GitLab / Jira"、"what about Azure DevOps"。答案永远一样：由 setup 选择跟踪器，而不是技能。

**更新技能之后需要重新运行它吗？**

v1.1 之后直接的答案是"需要"。技能自己的结束语则更温和：它说只有在切换跟踪器或推倒重来时才需要重跑。两种说法都站得住。种子模板在版本之间会变，所以一份来自旧版本的 `docs/agents/issue-tracker.md` 可能相对现在读取它的技能已经过时。如果某个下游技能的行为与文档描述的不一致，就重跑 setup。它很便宜。

**它写进了 `CLAUDE.md`，可我在用 Codex。**

这是一个已知缺口，而且仍未解决。文件选择规则是"如果 `CLAUDE.md` 存在就编辑它，否则 `AGENTS.md`"。它检查的是哪个文件存在，而不是正在运行哪个 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)。在一个留有 Claude Code 遗留 `CLAUDE.md` 的仓库里，技能把它的 `## Agent skills` 块写进了一个 Codex 永远不会读的文件。用户有两种变通办法：手动把那个块移到 `AGENTS.md`，或者保持 `AGENTS.md` 为权威版本、让 `CLAUDE.md` 成为一行指向它的指针。如果两个文件都不存在，技能会问你创建哪个，而不是自己挑。这让一些期待它替你决定的人感到困惑。

**它没有创建我的 triage 标签。**

它本来就不会。`docs/agents/triage-labels.md` 是一份*映射*：它告诉 `/triage` 你的跟踪器里哪些字符串对应那五个规范角色。它不运行 `gh label create`。在一个全新的 GitHub 仓库里这些标签还不存在，用户已不止一次把它当 bug 提交。两个后果：

- 如果你的跟踪器已经在用规范名，这份映射就是一张恒等表，没有任何要配置的。这是预期的常见情况，不是漏掉的一步。
- 这个技能也不创建 [wayfinder](https://aihero.dev/skills-wayfinder) 的 `wayfinder:map` 和 `wayfinder:<type>` 标签，而且 `gh issue create --label <missing>` 会失败而不是顺手创建标签。在 GitHub 仓库第一次运行 wayfinder 之前，手动创建它们。

**我能在这里配置其他技能的行为吗（[grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 的节奏、提问格式、语气）？**

不能。它配置三样东西：跟踪器、标签、文档布局。用户曾请求让它成为存放个人偏好设置的地方。答案是：技能保持有主见，不接受针对单个用户的配置。偏好应该作为普通指令放进你的 `CLAUDE.md`，每个技能本来就会读它。

**我可以把配置放在 `~/.claude`，而不是提交到每个仓库吗？**

目前不行。一位在许多仓库中使用这套技能的用户提出了这个待办请求，但用户级模式并不存在。每个仓库都带着自己的 `docs/agents/`。

**用一个技能去配置其他技能，不觉得奇怪吗？**

一条存在已久的抱怨认为奇怪，原话是："having a skill to set up the other skill does not feel right to me: that means the LLM is configuring its own skills."这个权衡是真实的。没有 setup 步骤，每个涉及 issue 的技能都得自带一份跟踪器说明的副本。产出是你可以阅读和编辑的 markdown，这就限制了风险。你可以读它写的每个文件并手动修改。日常改动就这样做，而不是再跑一次。

## It's working if

- `docs/agents/issue-tracker.md` 和 `docs/agents/domain.md` 都存在，如果装了 `triage` 还要有 `triage-labels.md`。
- 你的 harness 读取的指令文件里出现了 `## Agent skills` 一节，每行一个简短摘要指向上述各个文件。
- 它提议的跟踪器与你在用的 remote 匹配，标签字符串与你跟踪器里实际存在的标签匹配。
- 之后，`/to-tickets` 发布时不再问 issue 放在哪，`/triage` 应用标签而不是发明标签。
- 技能文件本身没有任何改动。如果 setup 编辑了某个 `SKILL.md`，那就是出了问题。

## Where it fits

`setup-matt-pocock-skills` 是 engineering 流程的**运行一次的 setup**，是其他一切都默认成立的前提，而不是链中的一步。它的邻居是它的读者们：[triage](https://aihero.dev/skills-triage)，应用这里写下的标签词汇；[to-spec](https://aihero.dev/skills-to-spec) 和 [to-tickets](https://aihero.dev/skills-to-tickets)，向这里指定的跟踪器发布；[wayfinder](https://aihero.dev/skills-wayfinder)，读取同一个跟踪器文件的"Wayfinding operations"一节来学习如何存储地图和子 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket)。[domain-modeling](https://aihero.dev/skills-domain-modeling) 之后会填充 setup 记录的领域文档布局。只有当你解决了某个术语或决策时，它才会创建 `GLOSSARY.md` 和 ADR，所以 setup 之后仓库还没有领域文档是正常的。至于下一步该用哪个技能，[ask-matt](https://aihero.dev/skills-ask-matt) 为整套技能路由。
