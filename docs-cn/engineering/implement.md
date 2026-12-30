## What it does

`implement` 构建已经决定了的工作。你把它指向一张 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket)、一份 [spec](https://www.aihero.dev/ai-coding-dictionary/spec)，或者你刚在对话里敲定的计划，它就写代码、在接缝处驱动 [tdd](https://aihero.dev/skills-tdd)、边走边做类型检查、在结尾运行 [code-review](https://aihero.dev/skills-code-review)、并提交到当前分支。

它绝不重开计划。没有访谈，没有澄清轮次，没有提出别的方案。上游敲定了什么，什么就是输入，技能的全部工作就是把它变成一次 commit。这就是它区别于对一个全新的 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 输入"build this"的地方，后者常常在构建的同时重新设计这项工作。

## When to reach for it

由你自己输入 `/implement` 来调用，agent 不会自己主动使用它。它带有 `disable-model-invocation: true`，所以其他技能也不能调用它。无论 [ask-matt](https://aihero.dev/skills-ask-matt) 还是 [to-tickets](https://aihero.dev/skills-to-tickets) 说"then `/implement` per ticket"，那都是对你这个人的指令，agent 不会自发去做。

工作目前在哪里，决定这是不是合适的技能：

| 工作是…… | 用哪个 |
| --- | --- |
| tracker 上的一张 ticket | `/implement #42`，每个[会话](https://www.aihero.dev/ai-coding-dictionary/session)一张 ticket，ticket 之间[清空上下文](https://www.aihero.dev/ai-coding-dictionary/clearing) |
| 一份 spec，还没拆分，而构建要跨多个会话 | 先用 [to-tickets](https://aihero.dev/skills-to-tickets)，然后每张 ticket 一个 `/implement` |
| 一份 spec，而构建很小 | 直接对 spec 用 `/implement` |
| 只存在于你刚结束的对话里，而且还很小 | 就地用 `/implement`，在同一个窗口里 |
| 还没写下来任何地方 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，如果没有代码库则用 [grill-me](https://aihero.dev/skills-grill-me) |
| 一个你想以测试先行构建的具体行为，没有 spec | 直接用 [tdd](https://aihero.dev/skills-tdd) |
| 已经构建好，而你想检查它 | 直接用 [code-review](https://aihero.dev/skills-code-review) |

同会话这种情况值得点名，因为技能自己的第一行没覆盖它。`SKILL.md` 说的是 "the spec or tickets"，这会让[模型](https://www.aihero.dev/ai-coding-dictionary/model)去找一个不存在的文件。如果计划只存在于对话线程里，调用时就说清楚。

## Prerequisites

`implement` 提交到你所在的分支。它不创建分支，也不问你。开始之前确认你正站在你想要这条工作落上去的分支上。

如果 ticket 来自 [to-tickets](https://aihero.dev/skills-to-tickets)，它们所在的 tracker 由 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 配置过。`code-review` 在收尾时读同一份配置来找到源头的 spec。

## What one run does

一次运行有五个步骤，按顺序：

1. 读取 ticket 和它的 spec（如果有），并找出接缝。
2. 在改变行为之前，驱动 [tdd](https://aihero.dev/skills-tdd)，它与你逐个 red-green 切片地确认接缝。
3. 频繁做类型检查，边走边跑单个测试文件。
4. 在结尾完整跑一次测试套件。
5. 运行 [code-review](https://aihero.dev/skills-code-review)，然后提交到当前分支。

一次运行覆盖一张 ticket。[to-tickets](https://aihero.dev/skills-to-tickets) 产出的 ticket 是 tracer-bullet 式的纵向切片，大小正好放进一个全新的[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)，所以预期的节奏是：清空上下文，实现一张 ticket，提交，再清空。每次运行只需要它自己的 ticket 和 spec，所以你可以丢掉上一张 ticket 的上下文。

## Pre-agreed seams

这个技能的核心概念是**接缝（seam）**：你观察行为、而不伸手进内部的公共边界。测试住在接缝上。当接缝在任何代码存在之前就被敲定时，测试就能活得久，你可以重写底下的实现而不改测试。

"预先敲定"这一点很重要，而它也是这个技能最薄弱的地方。`implement` 内部没有任何东西去敲定接缝。`tdd` 是那个会问的技能，而且它拒绝在未经确认的接缝上写测试。所以在实践中，敲定要么发生在上游的 spec 里，要么发生在运行的第一轮交互里。如果哪儿都没发生，运行就退化成"just write the code"，而没有任何东西警告你。在 spec 里写明接缝正是阻止这一点的方法。

## Common questions

**它跑完了，但我的 ticket 还开着，验收标准也还没勾。**

正确，而且是预期行为。`implement` 没有完成步骤。它停在 commit 上，从不碰工作项。在 GitHub Issues 和本地 markdown tracker 上都是如此，所以这不是 tracker 集成的问题。它也不会处理 `code-review` 产出的发现，不会勾掉源头 issue 上的 `- [ ]`。自己关闭 ticket、核对标准。这在依赖链上影响最大，因为 `to-tickets` 把前沿定义为阻塞者全部关闭的 ticket。如果没有任何东西被关闭，就永远没有任何东西变得可见地解除阻塞。

**我能一次指向我所有的 ticket，或者并行跑多个吗？**

用 `/implement` 不行：一次调用，一张 ticket。要在一次运行里处理整份 spec，用 [implement-spec](https://aihero.dev/skills-implement-spec)，它把前沿上 ready 的每张 ticket 交给一个在自己 worktree 里的 [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent)，然后把结果合并到一条集成分支上。在同一个 checkout 里并排跑多个 `/implement` 会话，不只是不受支持那么糟。一份实地报告描述了：一个会话里的 `git commit --amend` 落在了另一个会话的 commit 上，一个 stash 从 `refs/stash` 里消失，commit 落在了错误的分支上，而这都发生在一个下午、横跨三个 issue。这些会话共享同一个工作目录、同一个 index 和同一个 HEAD。用户用 git worktree 来绕过这个问题，但 `refs/stash` 在 worktree 之间也是共享的，所以只有 worktree 修不了 stash 那种情况。

**它能开 pull request 而不是直接提交吗？**

没有内置。它直接提交到当前分支。好几个人觉得这太激进，因为代码在他们能验证它能工作之前就落地了。没有配置开关，也没有 PR 模式。人们在调用时覆盖它（"commit to a branch and open a PR"），或者编辑技能的本地副本。当 agent 确实要写 PR 时，[pr](https://aihero.dev/skills-pr) 负责打磨正文。

**我能把评审从运行里去掉吗？**

可以。有些人不想让它在那里，因为一个 agent 评审自己刚写的代码，会偏向自己的方案。在一个全新会话里针对一个固定点运行 [code-review](https://aihero.dev/skills-code-review) 是有效的替代方案。同一种偏见正是那个技能把自己的两条轴放在独立 sub-agent 里运行的原因。

**一张 ticket 烧掉了 150k token。是我用法不对吗？**

多半不是。更可能是 ticket 太大了。一次运行要做代码库探索、每个接缝一轮 red-green、一次完整套件、一次评审，所以一张不平凡的 ticket 超过 100k [token](https://www.aihero.dev/ai-coding-dictionary/token)是常态，不是哪里坏了的信号。修复在上游。在 [to-tickets](https://aihero.dev/skills-to-tickets) 里把 ticket 调整到每个都能装进一个新窗口。如果单张 ticket 持续超限，拆分它，而不是调高 [effort](https://www.aihero.dev/ai-coding-dictionary/effort) 级别。

**`/implement #2` 在一个全新会话里对完全无关的东西动了工。**

agent 把 `#2` 解析到了上下文里的另一个编号列表，比如一个 todo 文件或清单，而不是配置的 tracker。`implement` 现在会从 issue tracker 拉取传入的引用（以及它的 spec，如果有），在开始前陈述 ticket 的标题，并在引用有歧义时询问。确认那个标题和你想要的 ticket 一致；传入 issue URL 或 `owner/repo#2` 则能完全消除歧义。

## It's working if

- 会话以读取 ticket 或 spec、并复述它将要构建什么开场，而不是问你要构建什么。
- 你能在 trace 里看到一次真实的 `tdd` Skill 工具调用，而不只是 diff 里冒出的测试。
- 类型检查和单个测试文件在运行中反复执行，完整套件在接近结尾时跑一次。
- 运行到达你当前分支上的一次 commit，而不需要你催它继续。
- diff 是一张 ticket 的量：贯穿每一层的纵向切片，而不是几张 ticket 扫在一起。

## Where it fits

`implement` 是主链条的构建步骤：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

它近旁的是 [to-tickets](https://aihero.dev/skills-to-tickets)（产出它消费的 ticket，并声明决定其顺序的阻塞边）、[tdd](https://aihero.dev/skills-tdd)（它在每个接缝处内部驱动后者）和 [code-review](https://aihero.dev/skills-code-review)（它在提交前运行后者）。它坐在规划技能的下游并信任它们。它不会重新校验交给它的东西的形状，所以一张结构糟糕的地图或一个横向分层的 ticket 会按原样被构建。

正是这种信任解释了为什么 [wayfinder](https://aihero.dev/skills-wayfinder) 在 [to-spec](https://aihero.dev/skills-to-spec) 处汇入主链条，而不是把它的地图直接循环进 `implement`。只有当工作量最终不大时，才从地图直接进 `implement`。

当你不确定自己在哪个流程里时，[ask-matt](https://aihero.dev/skills-ask-matt) 是覆盖整套技能的路由器。
