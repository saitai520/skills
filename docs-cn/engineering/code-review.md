## What it does

`code-review` 沿两条轴线审查你的工作树与一个你指定的固定点（commit、分支、tag、`main`、`HEAD~5`）之间的 diff。**Standards** 问代码是否遵循本仓库写代码的方式。**Spec** 问代码是否做到了原始 issue 或 [spec](https://www.aihero.dev/ai-coding-dictionary/spec) 要求的事。每条轴线在各自独立的 [sub-agent](https://www.aihero.dev/ai-coding-dictionary/subagent) 中运行，因此彼此看不到对方的推理过程。

这个技能从不合并或重排两条轴线的结果。报告最后给出 *每条轴线* 最严重的问题，并拒绝在两者之间指定唯一的胜者。一次改动可以过一条轴线而不及另一条。完全遵循每一条约定却实现了错误东西的代码，过 Standards、不过 Spec。完全做了 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) 要求的事却破坏仓库约定的代码则相反。混合的结论会让过关的那条轴线掩盖不及的那条。

## When to reach for it

输入 `/code-review`，或者当你要求 review 一个分支、一个 PR、进行中的工作，或"自 X 以来的改动"时，agent 会自动使用它。

| 你的情境 | 用哪个 |
| --- | --- |
| 存在一个 diff，你想知道它是否构建得正确 *而且* 是对的东西 | `code-review` |
| 你想在 diff 里找 bug：null 路径、竞态、差一错误 | 用 Claude Code 自带的 review，不用这个（见下文名称冲突） |
| 还没写任何代码，你想以测试先行的方式写 | [tdd](https://aihero.dev/skills-tdd) |
| 一整份 spec 需要构建，review 包含在内 | [implement](https://aihero.dev/skills-implement)，它自己会调用本技能 |
| 整个代码库漂移了，而不只是一个 diff | [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) |
| 有东西坏了，你不知道为什么 | [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) |

你必须提供固定点。如果不提供，技能会向你要一个而不是猜一个。在生成任何 sub-agent 之前，它会先检查 ref 能否解析、diff 是否为空，所以打错的分支名会在你面前失败，而不是在两个 sub-agent 内部失败。

## Prerequisites

Standards 轴不需要任何前提。它读取仓库记录的任何标准文档（`CODING_STANDARDS.md`、`CONTRIBUTING.md` 之类），在仓库没有任何记录时退回到一个内置基线。

Spec 轴需要存在一份可找到的 spec。它按这个顺序查找：

1. commit message 中的 issue 引用（`#123`、`Closes #45`、GitLab 的 `!67`），通过 tracker 文档获取。
2. 你作为参数传入的路径。
3. `docs/`、`specs/` 或 `.scratch/` 下与分支名或特性名匹配的 spec 文件。
4. 来问你。

第 1 步依赖 tracker 文档，由 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 写入。没有它，只要你给路径，这条轴依然可用。完全没有 spec 时，技能会跳过 Spec sub-agent，报告里写 "no spec available"，而不是凭空发明需求。

## The two axes

| | Standards | Spec |
| --- | --- | --- |
| 问题 | 构建得对吗？ | 是对的东西吗？ |
| 读取 | 仓库记录的标准，加上坏味道基线 | 原始 issue 或 spec |
| 报告 | 文档化的违规（可以判定硬伤），以及坏味道（永远是判断题） | 缺失或不完整的需求、范围蔓延、实现错误的需求 |
| 每条发现引用 | 标准文件和规则，或点名的坏味道加上对应的代码块 | spec 的某一行 |

这套设计是为了避开那种不了解你的标准的通用 review 技能。那种技能会标记你代码库里故意为之的东西，漏掉你的代码库赖以成立的不变量。所以仓库自己的文档是 Standards 轴上的 [primary source](https://www.aihero.dev/ai-coding-dictionary/primary-source)，**仓库永远优先**。

**坏味道基线（smell baseline）** 位于仓库标准之下。它是 Fowler《_Refactoring_》第三章的十二种代码坏味道：Mysterious Name、Duplicated Code、Feature Envy、Data Clumps、Primitive Obsession、Repeated Switches、Shotgun Surgery、Divergent Change、Speculative Generality、Message Chains、Middle Man、Refused Bequest。每一条都是带标签的启发式判断（"可能是 Feature Envy"），从来不是硬性违规。每一条都说明这个坏味道是什么以及如何修复，所以每条发现都自带修复方案，而不只是一句抱怨。两条轴线都跳过你的 linter 已经强制执行的内容。

## Common questions

**它和 Claude Code 自带的 `/code-review` 撞名了。我该怎么办？**

这是该技能被报告最多的问题，且尚未修复。Claude Code 自带一个 `/code-review`，做的事不一样：它在 diff 里找 bug，而这个技能检查 spec 合规和仓库标准。安装本技能库后，两者只有一个能赢，取决于你的安装方式：

- **插件市场安装。** 每个技能都会带上 `mattpocock-skills:` 前缀，内建的技能在无前缀名称下就很难触达了。
- **普通 skills 安装。** 本地文件获胜，这个技能会遮蔽内建的那个。

推荐的做法是关掉 Claude Code 的内建技能：在 `~/.claude/settings.json` 里设置 `"disableBundledSkills": true`。这能省下大量 [context](https://www.aihero.dev/ai-coding-dictionary/context)，冲突随之消失，而按名字调用 `code-review` 的技能（[implement](https://aihero.dev/skills-implement)、[implement-spec](https://aihero.dev/skills-implement-spec)）也能调到这个。这种遮蔽本身可以说是 Claude Code 的一个 [harness](https://www.aihero.dev/ai-coding-dictionary/harness) bug（技能作者本应可以自由命名技能），所以另一个办法是重命名本地副本。`npx skills update` 会撤销对 frontmatter 的编辑或目录改名。用户报告的长久解法是把这个技能 fork 成新名字，并从受管集合中去掉 `code-review`。记下你 fork 自哪个 commit，以便日后手工重新同步。

**它的 sub-agent 不断再次调用 `/code-review`，生出更多 agent。**

这是一个已知的未修复 bug。不止一个人复现过，分布在不止一个 harness 里。Standards 和 Spec 的提示词没有禁止委派，所以 sub-agent 可能再次找到这个技能并继续扩散。有一份报告达到了 50 个以上 agent。人们在 fork 上应用的修复是在两份 sub-agent 简报后各追加一行："Do not invoke `/code-review` or spawn additional agents: perform this review directly."（不要调用 `/code-review` 或生成更多 agent：直接完成本次审查。）有些人更愿意在 harness 层面处理，让所有技能都继承这个护栏。两者都还没有进入正式发布的技能。如果你无人值守地运行它，盯住 agent 数量。

**我应该在写代码的同一个 [session](https://www.aihero.dev/ai-coding-dictionary/session) 里运行它吗？**

最好用一个新的。正如一位读者所说："同一个 context 审查自己不是 review，是披着斜杠命令外衣的确认偏误。" 在创作 session 里做审查的 agent，其 context 中带着塑造了这段代码的每一个假设。一个独立的审查者则不会带着这些。这也是人们要求 [implement](https://aihero.dev/skills-implement) 去掉内置 review 步骤的原因，因为那一步是在刚写完 diff 的同一个 session 里运行 review。独立版本的做法是你自己从一个干净的 session 调用 `/code-review`。

**每个 ticket 之后跑一次，还是最后跑一次？**

两种都行，技能不替你决定。按 ticket 跑能让每个 diff 都足够小，Spec 轴因此有且只有一份明确的 spec 可以对照，这也是 `implement` 使用的模式。攒到分支末尾一起跑能抓到 ticket 之间的相互影响，那是逐 ticket 的各轮各自漏掉的。拿不准的话，按 ticket 审查，最后对分支点再跑一轮收尾。

**我可以相信这些发现吗？**

不核实就不能信。Sub-agent 的输出是假设，不是证据。有一个团队报告说它抓到了十几处基于散文式 review 漏掉的破坏性变更。技能按原样或稍加清理地合并两份报告。它不会逐条对照文件重新验证，所以一条发现可能引用了错误的位置或夸大影响。在按某条发现行动之前，先读它的引用。技能要求每条发现都带引用（一条标准规则、一个坏味道加它的代码块，或一行 spec），正是这一点让发现可核查。

**为什么每次运行它都能找到新的问题？**

每次修复都会加入新的待审代码，而 Standards 轴中判断题的那一半每次运行结果都不同。一位读者这样描述这个循环："/code-review 和 /improve-code-architecture 每次都能找到新东西。我实现修复，重跑这些技能，然后一次又一次。" 没有任何收敛保证。把一轮通过当作一份线索清单。对那些背后有引用规则支撑的线索采取行动，然后停下。不要循环运行它直到它变干净，因为它永远不会。

**它会审查我未提交的工作吗？**

会。它审查自与固定点的 merge-base 以来的全部内容：commit、已暂存和未暂存的改动，以及 git 没有忽略的新文件。你工作树里不相关的改动也会被审查，所以先把它们 stash 起来。

## It's working if

- 遇到坏 ref 或空 diff 时它拒绝启动，在任何 sub-agent 生成之前。
- 报告以两个独立块的形式到达，分别在 `## Standards` 和 `## Spec` 之下，而不是一份合并的清单。
- 每条 Standards 发现都点名你仓库某个文件中的一条规则或十二种坏味道之一，并引用代码块；每条 Spec 发现都引用 spec 的一行。
- 结尾摘要给出每条轴线最严重的问题，并拒绝指定一个总体胜者。
- 没有 spec 可用时，Spec 块如实说明，而不是列出它从代码里推断出的需求。

## Where it fits

`code-review` 是构建链条尾部的 review 步骤：`grill-with-docs → to-spec → to-tickets → implement → code-review → retro`。它也可以独立运行在你指向的任何分支或 PR 上。

- [implement](https://aihero.dev/skills-implement) 是最近的邻居。它驱动构建，并在 commit 之前调用本技能作为自己的收尾 review。[implement-spec](https://aihero.dev/skills-implement-spec) 在整个集成分支上同样做一次。
- [retro](https://aihero.dev/skills-retro) 在它之后出现并对它调优。当一个 session 显示 review 漏掉了某类错误时，`retro` 会提出一条检查或一条 `CODING_STANDARDS.md` 规则，供 Standards 轴此后读取。
- [pr](https://aihero.dev/skills-pr) 在被审查的工作提交上去之后撰写 PR 正文。
- [to-spec](https://aihero.dev/skills-to-spec) 和 [to-tickets](https://aihero.dev/skills-to-tickets) 产出 Spec 轴要对照的文档，所以一份含糊的 spec 会让这条轴同样含糊。
- [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 是整个代码库层面的对应物，因为这个技能只看一个 diff。

当你不确定情境需要哪个技能时，[ask-matt](https://aihero.dev/skills-ask-matt) 会在整个技能集之上为你路由。
