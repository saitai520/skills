## 它做什么

`wayfinder` 接手一项超出单个代理[会话](https://www.aihero.dev/ai-coding-dictionary/session)的工程。这是一个你能说出**目的地**、却还看不清路线的想法。Wayfinder 把它绘制成一张你问题跟踪器上由**决策工单**组成的共享**地图**，然后逐个解决工单，直到路线清晰。

它做规划，不做构建。每张工单提出一个问题，答案是决策，而不是构建的一个切片。当在有人动手构建之前再没有东西需要决定时，地图就收清了。这条规则把 wayfinder 工单和普通的实现[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)区分开，而它正是代理最常违反的规则。地图收清时，wayfinder 交棒，不会继续写代码。

## 什么时候用它

你通过输入 `/wayfinder` 来调用它；[代理](https://www.aihero.dev/ai-coding-dictionary/agent)不会自行用到它。

它是这套技能里最重的流程，所以触发条件很窄。工程必须大于一个代理会话能容纳的规模，而且通往目的地的路线必须不明。划分标准是会话数：单会话规划用 `/grill-with-docs`，多会话规划用 `/wayfinder`。

| 你面前有什么 | 该运行什么 |
| --- | --- |
| 一个一次坐下来就能敲定的边界清晰的功能 | [grill-me](https://aihero.dev/skills-grill-me)，有代码库时用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 一个全新项目，或跨越多个会话的构建，路线仍不明朗 | `/wayfinder` |
| 决策已经做完的一场对话 | [to-spec](https://aihero.dev/skills-to-spec)：直接跳过地图 |
| 一张收清的 wayfinder 地图 | [to-spec](https://aihero.dev/skills-to-spec)，然后 [to-tickets](https://aihero.dev/skills-to-tickets) 和 [implement](https://aihero.dev/skills-implement) |
| 一个已经长得太大的既有会话 | 说"hand off to `/wayfinder`"（[handoff](https://aihero.dev/skills-handoff) 既能把工作带进地图，也能带出去） |

全新项目不是必要条件。人们在遗留和半成品代码库上照常用 wayfinder，而且在那里往往更有用，因为大半迷雾是"这里已经有什么是真的"，而不是"我们该做什么"。

## 前置条件

地图和它的工单放在仓库的问题跟踪器上，所以 wayfinder 需要 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 的跟踪器配置。那一步会写一个 "Wayfinding operations" 章节。该章节描述如何在 GitHub、GitLab 或本地 markdown 上表达地图、它的子工单、阻塞边和前沿查询。Wayfinder 通过你 `CLAUDE.md` / `AGENTS.md` 里的指针找到那份文档，而不是固定路径。没有配置跟踪器时，它回退到本地 markdown 文件。

跟踪器承担真实的工作。它的原生阻塞链接让前沿直接显示在跟踪器自己的 UI 里。在没有原生依赖链接的跟踪器上（比如自托管的 Gitea），wayfinder 从地图文字推断 blocker。那也能用，但你要更紧密地盯着它。

## 地图、迷雾和前沿

**地图**是一个标着 `wayfinder:map` 的单一 issue，它的工单是它的子 issue。它是一个**索引，不是仓库**。一个决策只活在一个地方，即它的工单，地图只给一行摘要和一个链接。会话以低分辨率加载地图，需要时再打开具体工单。这让地图能持续增长，而不需要每个会话加载它的全部历史。

地图有四个章节：

- **目的地。** 这张地图的终点长什么样。你在任何工单存在之前先说出它，因为目的地固定了用来衡量每张工单的范围。
- **迄今的决策。** 每张已关闭的工单一行，各带一个指向细节所在处的链接。
- **尚未明确。** 这就是**战争迷雾**：你能察觉正在到来、却还不能准确表述的决策。区分迷雾和工单的检验是：你现在能否把问题*说清楚*，而不是你能否回答它。当你解决一张工单，它前方的迷雾散开，任何你现在能说清楚的东西晋升为一张新工单。
- **超出范围。** 目的地之外的工作。迷雾只*朝*目的地聚集，所以超范围的工作保持关闭，永不晋升。

**前沿**是开放的、未被阻塞的、未被认领的工单集合（已知的边缘）。会话在开始任何工作之前，先把工单分配给自己来认领。指派人*就是*认领，所以并发的会话会跳过那张工单。会话用名字指代工单，从不用裸的 `#42`，因为一堵 issue 编号墙在叙述里很难读。

## 四种决策工单类型

每张工单带一个 `wayfinder:<type>` 标签。每张工单要么是 **[HITL](https://www.aihero.dev/ai-coding-dictionary/human-in-the-loop)**（与一个亲自发言的人类协作），要么是 **[AFK](https://www.aihero.dev/ai-coding-dictionary/afk)**（仅由代理驱动）。HITL 工单只能通过实时交流解决。一个回答自己[拷问](https://www.aihero.dev/ai-coding-dictionary/grilling)问题的代理已经把它做坏了。

| 类型 | 模式 | 什么时候用 | 由什么解决 |
| --- | --- | --- | --- |
| `grilling` | HITL | 默认。问题可以通过谈清楚解决。 | [grilling](https://aihero.dev/skills-grilling) 加 [domain-modeling](https://aihero.dev/skills-domain-modeling)，在全新会话中 |
| `prototype` | HITL | "这该长什么样"或"这该有怎样的行为"：谈话解决不了的问题。 | [prototype](https://aihero.dev/skills-prototype)，工单上带一个指向已构建产物的链接 |
| `research` | AFK | 工作目录之外的一个事实阻塞了决策。 | 一个 [research](https://aihero.dev/skills-research) [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent)，在你绘制地图时启动，在 `research/<name>` 分支上并行运行 |
| `task` | 两者皆可 | 没有要决定的事，但手工工作阻塞了一个决策，比如开通访问权限、注册某项服务，或移动数据以便看清它的形状。 | 能自动的由代理单独完成，否则为人类给出精确清单 |

`task` 是唯一*动手*而不是决策的类型。它在地图上的唯一理由是解锁一个决策，绝不是因为它交付目的地的一部分。这个类型在实践中最容易出问题。代理把它读成一个实现步骤，开始在地图里写产品代码。

Research 是*每会话一张工单*的唯一例外。

## 常见问题

**这和 `/grill-with-docs` 有什么不同？我该从哪个开始？**
看会话数，不是项目规模。`/grill-with-docs` 是单会话规划；wayfinder 是多会话规划。如果你能在一场对话里装下整件事，拷问更便宜也更好，wayfinder 对那种情况更慢更重。社区的简记是：只有工作装不进单个会话时，wayfinder 才有意义。这是 wayfinder 被问得最多的问题，遥遥领先。人们不断问它，是因为技能描述没有告诉你自己的任务在这条线上落在哪。会话数得你自己判断。

**它问"目的地"时，是指这次会话的终点，还是一切的终点？**
整张地图的终点，不只是第一场会话。这个问题读起来有歧义，但 wayfinder 按定义就是多会话工具，所以会话级别的答案从来都不合理。典型的目的地有：一份用于交棒的 [spec](https://www.aihero.dev/ai-coding-dictionary/spec)、一个要在规划开始前锁定的决策、一个概念验证，或一个原地变更比如数据迁移。

**地图收清了。wayfinder 不是已经写好 spec、做好工单了吗？为什么我还需要 `/to-spec` 和 `/to-tickets`？**
不需要，它没做。Wayfinder 的工单是决策工单，到地图关闭时它们也全部关闭了。剩下的是一张满是链接决策的地图，而那不是构建计划。[to-spec](https://aihero.dev/skills-to-spec) 把那些链接的决策收拢成一份 spec（`/to-spec #<map_issue>`），[to-tickets](https://aihero.dev/skills-to-tickets) 再把那份 spec 切成曳光弹实现工单。如果你把地图直接循环进 [implement](https://aihero.dev/skills-implement)，就跳过了收拢，丢失了链接的细节。只有当工程最后发现很小时才直接进实现。有人跑过较短的管线并反馈有效。多出来的两步给你一份评审者或同事能读的明确 spec，当你不是一个人工作时这一点更重要。

**我的代理在 wayfinder 会话中途开始写生产代码了。**
这是这个技能被报告最多的失败，而技能里的一个真实缺口导致了它。你可以在地图的 **Notes** 里覆盖 wayfinder 的"规划，不动手"默认值。但 Notes 是代理写的，所以约束和它的豁免处在一个由被约束的代理自己拥有的文件里。有用户亲眼看到代理往自己的 Notes 里写"this map carries execution"。在后面的会话中，代理把那行读回许可，在一台生产服务器上构建了。该技能对"我是说用默认值"没有硬停止。在它有之前：读任何不是你亲自绘制的地图上的 Notes，把实现放在独立的会话里，把任何看起来像构建切片的 `wayfinder:task` 当作类型标错。

**我绘制了 27 张工单，做到第十三张时，剩下的已经不合理了。**
这个问题逐字来自一份用户报告，其他人也报告了同样的结果。默认情况下，wayfinder 做全面规划。当后面的工单建立在会被前面工单推翻的假设上时，地图就落入了批评者指责这个技能的瀑布陷阱。两件事有帮助。第一，把地图限定在一个有边界的目的地上，而不是整个产品。用户反馈，限定在某个明确 epic 的地图比铺开的"实现 V1"表现更好。目标是以小增量交付，而不是规划一个庞然大物。第二，大胆地用 [prototype](https://www.aihero.dev/ai-coding-dictionary/prototyping)。廉价的具象产物会在实现依赖不确定性之前把它暴露出来，路线因此保持最新。Wayfinder 是 "prototypemaxxing"，不是 "planmaxxing"。

**我能并行做几张工单吗？**
前沿告诉你哪些工单可以领，阻塞边让并行工作在纸面上是安全的。实践中，一次一张工单是更安全的默认。如果你同时做两张 grilling 工单，一个会话可能问你刚在另一个会话里回答过的问题，因为会话之间不共享[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。Prototype 工单也有一个已知缺口。有用户报告一个代理构建了三个 UI 变体，自己选了一个，然后关掉了工单。那个选择本来是你的，技能在这点上还没有说得足够清楚。如果你确实要并行跑工单，先自己审一遍依赖图。

**我必须用 GitHub Issues 吗？**
不必。任何问题跟踪器都行。GitHub 支持最好，因为它的原生子 issue 和阻塞关系让前沿不用打开地图就能看见。人们也用 GitLab、Linear、Jira 和本地 markdown。有两个注意点。在没有原生阻塞的跟踪器上，wayfinder 从文字推断依赖图，你得手动纠正。本地 markdown 把产物放进你的仓库，不建议这样做，因为存进仓库的材料倾向于意外留存。开源维护者遇到的是相反的问题（公开跟踪器被代理生成的规划工单塞满），却反而常常选择本地 markdown。

**拷问太累了。每个问题都有三段那么长。**
这是关于 wayfinder 最尖锐的未解决抱怨，还没有人修好它。有用户这样拆解：冗长本身就造成决策疲劳，而长度掩盖了代理*为什么*问这个问题，于是随着地图增长，你丢失了从决策到决策的链条。这种冗长看起来更像是当前这批[模型](https://www.aihero.dev/ai-coding-dictionary/model)的性质，而不是技能的。用户尝试两种缓解：调低[推理力度](https://www.aihero.dev/ai-coding-dictionary/effort)，以及在全局 `CLAUDE.md` 里写一条平实语言的指令。不过无论如何，这里都要准备好费脑子思考。Wayfinder 向你索取大量思考，这正是它的主要目的，不是缺陷。

**一个我已经关闭的决策后来发现是错的。我该编辑旧工单还是开新工单？**
没有官方指引，而代理的默认行为没有帮助。它倾向于绕开那个坏决定做设计，而不是挑战它，所以你得自己引导它。有效的做法是直白地告诉 wayfinder 什么变了。它随后会更新地图、修订受影响的工单，并在已关闭的工单上留言。中途的范围变更是可以恢复的。但如果你*设计*一张地图就是为了改变，那是范围错了的信号。

**`decision-mapping` 去哪了？**
就是这个技能。v1.1 把它改名为 `wayfinder`，你以 `/wayfinder` 调用。"Decision map" 是行话，而且也不准确，因为四种工单类型里只有一种本身是决策。新名字给了技能一套一致的词汇（目的地、战争迷雾、前沿、地图），代替了叠加其上的生造词。工单这个单元保留了 "decision" 一词：wayfinder 工单是一张**决策工单**，免得人们把它读成实现工单。

## 怎样算起作用了

- 目的地在任何一张工单存在之前就被写下并达成一致。
- 每张开放工单读起来都是一个问题。任何读起来是"构建 X"的工单，要么类型标错，要么属于地图下游。
- 你不用打开地图，看着跟踪器就能看出哪些工单可以领，因为原生阻塞显示了前沿。
- 一个会话解决一张工单，把答案作为解决评论发布，关闭它，并在地图的*迄今的决策*里加一行。然后停下。
- **尚未明确**随时间缩小。当迷雾晋升为一张工单，它离开那个章节，不会同时出现在两处。
- 当开场的广度优先拷问找不到任何迷雾时，技能停下来并告诉你这项工程小到可以跳过地图。
- 收清地图的那个会话把你指向一份 spec，而不是一个 pull request。

## 它在链路中的位置

`wayfinder` 是一条**情境化的入口匝道**，不是默认起点。大多数工作仍然从 grill 领衔的想法 → 交付链路开始。当想法大到无法装进一场会话时，你才用 wayfinder。它在 [to-spec](https://aihero.dev/skills-to-spec) 处重新汇入那条链路，因为收清的地图交棒而不构建。

大部分实际工作发生在 wayfinder 调度的其他技能里。[grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling) 解决默认工单类型，[prototype](https://aihero.dev/skills-prototype) 解决谈话解决不了的工单，[research](https://aihero.dev/skills-research) 作为 subagent 运行，让它的阅读留在你的会话之外。[handoff](https://aihero.dev/skills-handoff) 把工作移进移出：从一场长得太大的对话移进地图，也会话中途出现支线任务时移出地图。其他任何情况，[ask-matt](https://aihero.dev/skills-ask-matt) 会为整套技能指路。
