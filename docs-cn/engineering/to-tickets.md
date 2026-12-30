## 它做什么

`to-tickets` 接收一个计划、一份 [spec](https://www.aihero.dev/ai-coding-dictionary/spec)，或你所在的对话，把它拆解成一组发布在你问题跟踪器上的**[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)**。每张工单声明自己的**阻塞边**：必须在它开始之前完成的其他工单。

每张工单都是一枚**[曳光弹](https://www.aihero.dev/tracer-bullets)**：一条穿过变更每一层（schema、API、UI、测试）的窄而完整的路径，落地当天就能单独演示。这正是它与那种显而易见的拆分方式的区别，后者是一层一层地切、最后才集成。它还把每张工单的尺寸控制在单个全新的[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)之内，因为拾取工单的是一个从没见过你的 spec 的[会话](https://www.aihero.dev/ai-coding-dictionary/session)。

## 什么时候用它

你通过输入 `/to-tickets` 来调用它。[代理](https://www.aihero.dev/ai-coding-dictionary/agent)不会自行用到它。

| 你所处的位置 | 该运行什么 |
| --- | --- |
| 你有一份 spec issue，且构建跨越多个会话 | `/to-tickets`，或 `/to-tickets #<spec_issue>` |
| 计划只在对话里，从未落成文字 | `/to-tickets` 直接读对话线程，不需要 spec |
| 整个变更装得进一个[上下文窗口](https://www.aihero.dev/what-is-the-context-window) | [implement](https://aihero.dev/skills-implement)，跳过工单 |
| 什么都还没决定 | 先 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，再 [to-spec](https://aihero.dev/skills-to-spec) |
| 一张 [wayfinder](https://aihero.dev/skills-wayfinder) 地图已经收清 | 先跑 [to-spec](https://aihero.dev/skills-to-spec) 收拢地图，然后 `/to-tickets` |

`to-tickets` 产出的工单天生就是 agent-ready 的。不要对它们跑 [triage](https://aihero.dev/skills-triage)。Triage 是为别人送来的工作准备的。

## 前置条件

`to-tickets` 要发布到跟踪器，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须已为这个仓库配置好跟踪器，连同 triage-label 词汇。两种都行：GitHub 或 Linear 这样的真实跟踪器，或者 `.scratch/` 下的本地 markdown 文件，后者无需额外配置即可使用。

## 曳光弹，不是层

**横向**切片交付变更中的一层。每一层都落地之前，什么都不能工作，而且每张工单的验收标准都得伸进另一张工单拥有的工作里。**纵向**切片（即曳光弹）一次交付一条穿过所有层的细路径，所以它能被单独验证，并拥有它要接受评分的一切。

这是人们最常违反的规则。有一个团队按层切了一个 26 张工单的栈（corpus、producer、aggregator、selector），结果每关闭一张工单要跑大约二十次代理，其中约四分之三是返工。他们自己的复盘把每一类失败都归因于横向切片，而不是实现本身。

在任何东西发布之前有两件事发生。`to-tickets` 寻找预重构（"先让变更变容易，再做那个容易的变更"这一原则），并把这类工作排在前面。然后它把拆分结果以编号列表呈现，并就其向你提问：粒度对不对，阻塞边是不是真实存在的，有没有该合并或该拆分的。在你批准之前什么都不会进入跟踪器，而那轮问答就是你反推的地方。

## 阻塞边

这些边才是这个产物的核心价值。它们以两种方式起作用，取决于跟踪器：

| 跟踪器 | 边存在哪里 | 怎么使用它们 |
| --- | --- | --- |
| 本地 markdown | `.scratch/<feature>/issues/<NN>-<slug>.md` 下每张工单一个文件中的文字，blocker 在前编号 | 从上到下，手动进行 |
| 真实跟踪器（GitHub、Linear） | 原生阻塞链接，或跟踪器支持时的子 issue | blocker 全部完成的任何工单都在**前沿**上，可以领取 |

无论哪种方式，边都在工单里。跟踪器只决定是否有东西能并行地执行它们。`to-tickets` 生产产物；运行它们（一次一个会话，或一个编队）是你的工作，不是技能的。

## 宽重构例外

有一种形状会打破曳光弹规则。**宽重构**是单个机械性变更（重命名一列、改一个共享符号的类型），其**波及半径**覆盖整个代码库。一次编辑破坏数千个调用点，所以没有任何纵向切片能以绿色落地。

`to-tickets` 改用**expand–contract** 的顺序来编排它：

- **Expand**：在旧形式旁边加上新形式，什么都不破坏。
- **Migrate**：按波及半径分批迁移调用点（按包、按目录），一批一张工单，每张都被 expand 阻塞。CI 保持绿色，因为旧形式还在。
- **Contract**：在没有调用者残留后删除旧形式，这张工单被所有 migrate 批次阻塞。

在连批次都无法各自保持绿色的地方，它们共享一条集成分支，并全部阻塞一张最终的 integrate-and-verify 工单。CI 只需要在那张工单上是绿色的。

## 常见问题

**一个三行的变更，它产出了十二张工单。**
过度拆分是这个技能被报告最多的问题，很多用户都遇到过。[模型](https://www.aihero.dev/ai-coding-dictionary/model)默认产出原子单元，丢掉了让它们有意义的分组。问答环节正是你修正这一点的地方。让它合并工单，它就会合并。还有一个下限。如果整个变更装得进一个上下文窗口，你根本不需要这个技能。直接去 [implement](https://aihero.dev/skills-implement)。

**工单按层出来了：schema 全在一张里，API 全在另一张里。**
这正是纵向切片规则要防的失败，而技能有时仍然会产出它。在问答环节抓住它，对每张工单问一个问题：做完之后我能演示什么？没有答案的工单就是横向切片。有些人因此在每张工单里加一行 "demo path"，并反馈说这会把模型推向纵向切片。

**在 GitHub 上，工单没有被创建为 spec issue 的子 issue。**
这个问题在十几次运行和多个模型中都被报告过，[issue #554 里最完整](https://github.com/mattpocock/skills/issues/554)。已修复：`to-tickets` 现在把每张工单创建为其来源 issue 的子 issue，GitHub 跟踪器模板给出了命令（`gh issue create --parent <n>`，`gh` 2.94+）。重新运行 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 来刷新较旧的 `docs/agents/issue-tracker.md`。

**"Blocked by" 被写进了 issue 正文，而不是真正的阻塞链接。**
这是同类问题，[issue #513 里被报告](https://github.com/mattpocock/skills/issues/513)，代理甚至声称 GitHub 根本没有原生阻塞关系。有的：`gh issue create --blocked-by 12,15`。因为技能先发布 blocker，创建时它们的编号总是可用的。正文里的文字是为没有原生边的跟踪器准备的兜底，而不是默认。工单模板现在在边是原生的时会省略 `## Blocked by`。

**本地工单去哪了？v1.1 的说明里写的是根目录的 `tickets.md`。**
确实写过，那是个缺陷。单一共享文件在并行代理写入时还会造成竞态条件。本地模式现在在 `.scratch/<feature-slug>/issues/<NN>-<slug>.md` 下为每张工单写一个文件，按依赖顺序排列，与本地跟踪器模板早已描述的布局一致。`NN` 前缀是真实的工单 ID，所以 `/implement 03` 能用，不用重打一长串标题。

**它读我的 spec 时一直被截断。**
一份很大的 spec 可能超出跟踪器 issue 能干净返回的范围。没有本地副本可以兜底，于是代理不断消耗[工具调用](https://www.aihero.dev/ai-coding-dictionary/tool-call)去分块拉取，永远到不了结尾。在 `/to-spec` 和 `/to-tickets` 之间不要[清空](https://www.aihero.dev/ai-coding-dictionary/clearing)或[压缩](https://www.aihero.dev/ai-coding-dictionary/compaction)。在同一个上下文窗口里跑它们，代理就永远不需要重新拉取 spec。

**验收标准什么都没评到：有些在工作开始前就已经通过了。**
模板只要求写标准，完全没说它们能否失败，所以这会发生。三种形状反复出现：在基础提交上就已经为真的标准、只有另一张工单的工作才能满足的标准，以及复述请求而非从产物中推导的标准。纵向切片能防止其中大部分，因为交付新行为的切片在基础提交上必然失败。手工检查仍然值得做。对每条标准，说出能证明它为假的那个观察，并确认它在实现者起跑的那个提交上会失败。

**工单已发布。我到底怎么运行它们？**
技能止步于产物，没有自动派发模式。派发是手动的：看一眼看板，数一数没有未完成 blocker 的工单，然后开那么多代理会话。给每张工单一个全新的上下文，并在会话之间清空。[implement](https://aihero.dev/skills-implement) 在完成时并不能可靠地关闭或勾掉工单，无论 GitHub 还是本地 markdown，所以工单状态要你自己更新。

## 怎样算起作用了

- 每张工单都能回答"做完之后我能演示什么？"，而且答案是行为，不是一层。
- 列表以编号形式回到你面前，每张都带一行 "Blocked by"，在任何发布之前。
- 最顶上的工单没有 blocker，可以立即开始。
- 工单正文里没有文件路径或行号，除非是原型产出的一段代码。
- 每张工单读起来像一个全新的会话不需要你在场就能完成的东西。
- 找到的预重构排在顺序最前面，而不是混进特性工单里。

## 它在链路中的位置

`to-tickets` 是主构建链路中的一步：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

上游是 [to-spec](https://aihero.dev/skills-to-spec)，它交给它一份敲定好的 spec 供切分。两者保持在同一个上下文窗口里，中间不要清空。下游是 [implement](https://aihero.dev/skills-implement)，每个全新会话构建一张工单，测试部分驱动 [tdd](https://aihero.dev/skills-tdd)，最后以 [code-review](https://aihero.dev/skills-code-review) 收尾。[implement-spec](https://aihero.dev/skills-implement-spec) 是另一条下去的路。它把同样的阻塞边当作任务图来读，在一条集成分支上并行构建所有就绪的工单。当你不确定哪个技能或流程合适时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
