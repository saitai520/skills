## What it does

`implement-spec` 接收一份 [spec](https://www.aihero.dev/ai-coding-dictionary/spec) 和它的 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket)，在一次运行里把全部工作落地。编排 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 把每个 ticket 交给一个在自己 git worktree 里工作的 implementer [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent)，把每个完成的分支合并进一条单一的**集成分支（integration branch）**，对结果运行 [code-review](https://aihero.dev/skills-code-review)，然后解决（resolve）这些 ticket。

它把 ticket 读作一张**任务图（task graph）**，而不是一个列表。阻塞边（blocking edge）决定什么可以启动，所以在任一时刻都存在一条**前沿（frontier）**：阻塞它的 ticket 已全部落地的那些 ticket，前沿上的每个 ticket 同时运行。这就是它与逐个处理 ticket 的区别。图的形状决定节奏，而不是 ticket 在 tracker 上的排列顺序。

## When to reach for it

你通过输入 `/implement-spec` 来调用它，agent 不会自己主动使用它。

| 你的情况 | 用哪个 |
| --- | --- |
| 一份 spec，已拆成带阻塞边的 ticket，想在一次运行里落地 | `/implement-spec` |
| 一次一个 ticket，在你自己的[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)里，ticket 之间[清空上下文](https://www.aihero.dev/ai-coding-dictionary/clearing) | [implement](https://aihero.dev/skills-implement) |
| 一份还没拆成 ticket 的 spec | 先用 [to-tickets](https://aihero.dev/skills-to-tickets) |
| 一小块没有真正的图结构的工作 | 直接用 [implement](https://aihero.dev/skills-implement) |

## Prerequisites

- **一个 issue tracker。**技能从 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 配置的 tracker 上读取并解决 ticket。如果没有配置过，它会停下来告诉你先运行那个技能，而不是瞎猜。
- **带阻塞边的 ticket**，即 [to-tickets](https://aihero.dev/skills-to-tickets) 写出的那种。没有边，图就是平的，所有 ticket 同时启动。
- **一个能在后台运行 subagent、并给每个 subagent 分配 git worktree 的 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)。**这个技能的存在意义就是并发运行 ticket，所以在一个逐个运行 subagent 的 harness 上，它只是一个更慢的 `implement`。

## The integration branch

所有工作落在同一条分支上。每个 implementer：

1. 开始前确认自己的 worktree 基于集成分支，
2. 用 [tdd](https://aihero.dev/skills-tdd) 构建 ticket，一次一个 red-green 切片，
3. 在报告完成之前把集成分支的 tip 合并进自己的分支，这样落地时就是一个 fast-forward。

是否存在 pull request 由 tracker 决定。如果你的 tracker 通过 PR 关闭工作，或者你要求一个，技能会在第一次合并后开一个 draft PR。结束时它会重写 PR 正文，把 code review 的报告评论到 PR 上，并把它标记为 ready。否则运行停在集成分支上，每个 ticket 按你的 tracker 关闭工作的方式被解决，这在本地 markdown tracker 上完全离线可用。

Implementer 通过[上下文指针（context pointer）](https://www.aihero.dev/ai-coding-dictionary/context-pointer)（spec、ticket、共享的探索笔记、更早的 commit）与编排者沟通，而不是粘贴摘要。这让每个 subagent 的 prompt 保持很小，也给编排者的窗口留出容纳任务图的空间。

## Common questions

**这和我自己对每个 ticket 跑 `/implement` 有什么不同？**

这个问题正是这个技能存在的理由。它发布之前，人们不断造自己的版本，一位用户这样描述需求：当"一份 spec 可能包含 5 个以上 ticket"时，他想要"subagents 实现这些 ticket"，而不是"逐个创建新会话、告诉它们实现一个 ticket"。用 `implement` 时你是调度员：每个 ticket 一个[会话](https://www.aihero.dev/ai-coding-dictionary/session)，中间清空上下文，自己记住哪些 ticket 已解除阻塞。`implement-spec` 把这个工作交给一个编排会话。代价是你不再在每个 ticket 落地时阅读它的工作；你在最后评审集成分支。要开始一次运行，清空上下文，输入 `/implement-spec` 加一个指向 spec 的指针（一个 issue 编号或一个文件路径）。对于没有真正的图结构的小变更，跳过它，直接用 `implement`。

**它需要 GitHub 吗？我希望它停在分支上。**

不需要了，不再需要。一位喜欢 in-progress 版本的用户提的正是这个意见："it creates a PR at the end, which requires an online repository like GitHub. I wish it could do the same work offline and stop at the branch where all the work is merged." 现在运行结束在集成分支上。只有当配置的 tracker 通过 PR 关闭工作、或者你要求时，才会开 PR，所以在本地 markdown tracker 上，运行以所有 ticket 被解决、工作合并到分支上而结束。

**它的评审加修复循环跑了好几个小时，或者一直在"修复"还没构建的 ticket。**

两种情况都发生在 `code-review` 运行在技能给它指定的那一个时点之外的任何时候。它把代码与整份 spec 比较，所以只有在每个 ticket 都落地之后才有意义。如果它在运行中途跑起来，每个未构建的 ticket 都读作一次失败。于是 agent 去构建那个 ticket，而这又触发一次评审。在结尾，技能运行一次 `code-review`，把所有发现交给一个 fix subagent，但它在修复之后还没有说明何时停止。有用户报告过一个五 ticket 的 feature，"the review and fix loop took roughly four hours"。如果你看到第二场宽泛的评审开始，告诉它对已修复的发现跑聚焦检查然后停止。要预期第一次评审会找出真实的问题。运行的产出是一份由评审来完善的草稿，不是可以直接发布的东西。

**它像 implement 一样驱动 tdd 吗？**

现在是了，虽然一开始不是。运行 in-progress 版本的用户注意到 "the implementer subagents don't inherit the /tdd directive"，于是从单个 ticket 扩展到整份 spec 时 red-green 就中断了。现在每个 implementer 都用 `tdd` 构建 ticket。但仍然没有一个让你交互式确认接缝（seam）的步骤，`implement` 会话里有；如果你想把接缝钉死，就在 spec 或 ticket 里写明。

**两个并行运行的 implementer 在同一个文件上相撞了，或者对同一个东西取了不同的名字。**

Worktree 不能消除冲突，只是把冲突推迟到合并时。从 ticket 文本写出的阻塞边是对"这个 ticket 会碰哪些文件"的猜测，而两个关于"代码库不同部分"的 ticket 仍会共享一个 message catalogue、一个 config registry 或一个类型。每个 implementer 只看到自己的 ticket 和共享笔记，从看不到对方的进行中的工作，所以有用户的 web ticket 和 mobile ticket 把同一个字符串分别加成了 `blockedSince` 和 `blockedOn`。当两个前沿 ticket 碰同一个共享文件时，要么在它们之间加一条阻塞边让它们先后运行，要么在探索笔记里固定每个 ticket 要添加的确切名字。

**被阻塞的 ticket 一直不启动，即使阻塞它的 ticket 已经合并。**

这是 GitHub 上的一个已知问题。tracker 的 blocked-by 计数只在阻塞者*关闭*时下降，而 ticket 通常在 PR 合并时才关闭，那已经是运行的结尾了。tracker 是起始图的正确来源，但在运行中途是过时的。让编排者自己跟踪哪些 ticket 已合并进集成分支，并据此计算前沿。

**它能取代 Sandcastle 或某个 AFK 脚本吗？**

不能。人们这么问是因为这些技能现在伸进了实现领域："is Sandcastle still relevant? Your skills now seem to be able to handle implementation as well." `implement-spec` 让一个 agent 在一个 harness 会话内负责编排，这不需要基础设施，而且让你可以旁观和干预。对于真正 [AFK](https://www.aihero.dev/ai-coding-dictionary/afk) 的工作，一个确定性的循环（[Sandcastle](https://github.com/mattpocock/sandcastle)、一个 shell 脚本、一个 CI job）更快、更便宜、更可靠，因为没有 agent 来做编排决策。

**某个 ticket 的关键测试在它的 worktree 里被跳过了，而它报告了绿色。**

Worktree 只包含 git 跟踪的内容。读取被 gitignore 的 fixture、本地数据库或凭据的测试在那里会静默跳过。对于验证依赖未跟踪材料的 ticket，让编排者改在主 checkout 里运行。

## It's working if

- 只要图允许，就有多个 implementer 同时在跑，而不是一个接一个。
- 一个 ticket 的最后一个阻塞者一落到集成分支上，它就开始，而不是等整场运行结束。
- 每个 ticket 的 trace 里都能看到 `tdd` 在运行，代码之前有失败的测试。
- 合并进集成分支都是 fast-forward，而不是冲突解决。
- 运行结束在一条分支上，所有 ticket 都被解决，只有你的 tracker 想要 PR 时才有 PR。

## Where it fits

`implement-spec` 是主链条的构建步骤，是对每个 ticket 跑一次 [implement](https://aihero.dev/skills-implement) 的并行替代：

```txt
grill-with-docs → to-spec → to-tickets → implement-spec → retro
```

它近旁的是 [to-tickets](https://aihero.dev/skills-to-tickets)（声明它读作任务图的阻塞边）和 [code-review](https://aihero.dev/skills-code-review)（它在收尾前对集成分支运行后者）。当你不确定自己在哪个流程里时，[ask-matt](https://aihero.dev/skills-ask-matt) 是覆盖整套技能的路由器。
