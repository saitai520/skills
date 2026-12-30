## What it does

`grill-with-docs` 就一个计划或设计对你进行访谈，直到你和 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 对它共享同一种理解，并且在过程中把词汇和艰难的决策写进你的仓库。它和 [grill-me](https://aihero.dev/skills-grill-me) 跑的是同一种访谈（一轮问题，然后等待，再下一轮），只是瞄准了一个代码库。

它是**[有状态（stateful）](https://www.aihero.dev/ai-coding-dictionary/stateful)**的。其他所有 grilling 技能都把[会话](https://www.aihero.dev/ai-coding-dictionary/session)留在你脑子里；这个技能把文件留在磁盘上。当一个术语敲定时，技能立刻把它写入 `GLOSSARY.md`，而不是最后批量写入。当一个决策通过三道门槛时，技能把它写成一份 ADR。这就是全部的区别，而它也是人们对这个技能大多数不满的来源。这些产物是真实仓库里的真实文件，所以它们可能在你期待时缺失，也可能在多个人共同维护时发生漂移。

## When to reach for it

你通过输入 `/grill-with-docs` 来调用它，agent 不会自己主动使用它。

在一项变更开始时、在一个仓库里、当计划还模糊、用词还没敲定时使用它。它是单会话工具。你想要哪个 grilling 技能取决于你面前是什么：

| 你手上有什么 | 用哪个 |
| --- | --- |
| 你根本没有在一个工作目录里工作 | [grill-me](https://aihero.dev/skills-grill-me) |
| 一个仓库，一项变更可以在一个会话里敲定 | `grill-with-docs` |
| 一项大到一个会话装不下的工作（greenfield 项目、大型 feature） | [wayfinder](https://aihero.dev/skills-wayfinder) |
| 一个完全没有领域文档的仓库，而且没有特定的 feature | `grill-with-docs`，瞄准仓库而不是某项变更 |
| 一个决策卡在别人脑子里的知识上 | [to-questionnaire](https://aihero.dev/skills-to-questionnaire) |

wayfinder 的分界线归结为会话数：单会话规划用 `/grill-with-docs`，多会话规划用 `/wayfinder`。

## Prerequisites

这个技能会写入你的仓库，所以你需要在一个可以安全写入的地方。敲定的术语写入根目录的 `GLOSSARY.md` 词汇表，如果根目录的 `GLOSSARY-MAP.md` 把仓库标记为多上下文，则写入相关上下文自己的 `GLOSSARY.md`。决策写入 `docs/adr/`。技能只在需要时才创建这两者。在第一个术语或决策敲定之前什么都不存在，所以你不需要提前设置任何东西。

它还需要另外两个技能在场，因为它自己的 `SKILL.md` 只有一行、把工作委托给它们。[grilling](https://aihero.dev/skills-grilling) 提供访谈，[domain-modeling](https://aihero.dev/skills-domain-modeling) 提供写入。只安装 `grill-with-docs` 得到的是一个不能工作的技能。

## The paper trail

一次会话产出三样东西，它们并不平等。

| 敲定了什么 | 落在哪里 |
| --- | --- |
| 一个术语：项目自己对某个东西的叫法 | `GLOSSARY.md`，边谈边写，敲定的那一刻 |
| 一个难以逆转、没有背景会令人意外、且是真实权衡的决策 | `docs/adr/` 下的一份 ADR |
| 你做出的其他一切 | 只在对话里，别无他处 |

第三行是最容易让人中招的。`GLOSSARY.md` 只是词汇表。它不含实现细节，不含 [spec](https://www.aihero.dev/ai-coding-dictionary/spec)，也不含草稿笔记。一份 ADR 需要三个条件同时满足，所以大多数决策不够格，大多数会话一份都不产出。一次会话得到一份更锋利的词汇表、零份 ADR，是按设计在正常工作，但这意味着你们达成的大多数共识只存在于你们达成它的那个[上下文窗口（context window）](https://www.aihero.dev/ai-coding-dictionary/context-window)里。把这段对话交给 [to-spec](https://aihero.dev/skills-to-spec)，而不是[清空（clearing）](https://www.aihero.dev/ai-coding-dictionary/clearing)它。

词汇表是主要产出。这个技能构建领域语言：项目自己的词，敲定一次，之后你、agent 和你的同事都不必再重新推敲。并非所有人都认为这能提升 agent 的表现。最有力的反对意见是：一个术语和它的平实英文展开，从[模型](https://www.aihero.dev/ai-coding-dictionary/model)那里得到的是同样的结果，这套词汇主要是缩短了共享它的人类之间的沟通。按这种观点，词汇表仍然有价值，只是价值归人类。

## Common questions

**该用这个还是 `/wayfinder`？**
范围决定一切。凡是一个会话能敲定的都用这个；工作大到一个会话装不下时用 [wayfinder](https://aihero.dev/skills-wayfinder)，它先把工作绘制成一张由决策 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) 组成的地图。wayfinder 更慢、更重，在一个范围明确的 feature 上用它是最常见的错误。它不取代这个技能，而且对地图中适合单会话的部分，它可以发起一次 [grilling 会话](https://www.aihero.dev/my-grill-me-skill-has-gone-viral)。

**它跑完了，但没有出现 `GLOSSARY.md`，也没有 ADR。**
已知有两个原因。第一个是确实没有东西够格。ADR 需要三道门槛全过，而一次没有产生新词汇的变更会话没有东西可写。第二个是真正的 bug。当这个技能运行在另一个编排层之内（一个 spec-driven-development 包装器、一个多 agent 框架、把它当作别人流水线里一步的规则）时，用户报告写文件的那一半静默地没有发生，而访谈仍然在跑。这个 bug 已立案，尚未修复。如果你处于这种配置下，在信任会话的输出之前先检查工作目录。

**它把所有问题一次性问完，没有任何建议，而且从头到尾没提 `GLOSSARY.md`。**
这是技能没能加载它的两个依赖。因为 `SKILL.md` 只是一行委托，一个没有拾起 [grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling) 的 agent 只能靠猜 grilling 是什么意思，于是你得到一次性砸过来的所有问题、没有任何结构。部分加载更让人困惑：`grilling` 加载了，`domain-modeling` 没有，于是你得到一次不错的访谈、却没有留下任何书面记录。这种情况的发生频率取决于模型和 [effort](https://www.aihero.dev/ai-coding-dictionary/effort) 级别，它是这个技能被报告最多的问题。如果你怀疑发生了，直接问 agent 它加载了哪些技能。

**我的其他决策都去哪了？**
只在对话里。这是关于这个技能最严肃的 open 投诉。词汇表不是 spec，大多数回答不配得到一份 ADR，也没有任何记录把每个敲定的答案关联到一份 spec、一张 ticket 和一个测试。后续步骤会把精确的答案（顺序保证、负面需求、数值默认值）软化成更弱的措辞，结果可能看起来完整，却丢掉了你敲定的东西。目前，请保留会话，直接喂给 [to-spec](https://aihero.dev/skills-to-spec)。然后对照你自己的回答重读 spec，而不是假定它已经捕捉到了。

**我能把它指向一个完全没有文档的现有仓库吗？**
可以。对一个没有 ADR、没有领域语言、没有设计原则的代码库，这正是合适的技能：调用它并说 "help me document my repo"。用户常把它与 [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 搭配来构建或修复 `GLOSSARY.md`。预期需要你来引导。它读代码并就发现的东西问你，由你决定代码库里已有的那些词哪些是对的。

**会话结束后我该做什么？**
技能的结束消息常常是开放的，这是一个已知问题。主流程里的答案是 [to-spec](https://aihero.dev/skills-to-spec)，就在同一个对话里。如果变更小到可以立即构建，直接进 [implement](https://aihero.dev/skills-implement)。

**它为什么叫这个名字？**
没有人对这个名字满意。有人 open 提议改名为 `grill-domain-model`，这个名字更准确地描述了行为。目前没有任何进展。如果改名真的落地，文档页会跟着改，URL 也会变。

## It's working if

- `GLOSSARY.md` 在会话*进行中*逐个术语地变化，而不是在结尾一次性出现。
- 词汇表读起来是纯粹的词汇（你项目的词加上紧凑的定义），不含实现细节或类似 spec 的行文。
- 代码库能回答的问题由读代码库回答，而不是问到你头上。
- 你得到很少或零份 ADR，而得到的那些都是你不想再争论一遍的决策。
- 它质疑你用过的某个词，因为你现有的词汇表对它的定义不同。

## Where it fits

`grill-with-docs` 是主构建链条的头部：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

它位于任何东西被写成 spec 之前。它产出共享的理解和敲定的词汇，[to-spec](https://aihero.dev/skills-to-spec) 随后在此基础上进行综合，而不再对你进行二次访谈。它近旁的是 [grill-me](https://aihero.dev/skills-grill-me)（同一种访谈，但没有仓库、不写文件）和 [domain-modeling](https://aihero.dev/skills-domain-modeling)（它所驱动的词汇表加 ADR 纪律）；两者都用 [grilling](https://aihero.dev/skills-grilling) 这个原语做访谈。在它的上游，[wayfinder](https://aihero.dev/skills-wayfinder) 为大到一个会话装不下的工作绘制地图，并可以把地图的一部分交回给它。当你不确定哪个技能或流程合适时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。
