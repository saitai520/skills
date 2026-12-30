## 它做什么

`to-spec` 把你刚结束的对话变成一份**[spec](https://www.aihero.dev/ai-coding-dictionary/spec)**，并将其作为单个 issue 发布到你的问题跟踪器。

它不会访谈你。当你用到它时，决策已经做完了。所以它综合已知的信息（来自对话线程、代码库、你的 `GLOSSARY.md` 和 ADR），而不会开启新一轮提问。spec 记录的是你已经做出的决定。它不是用来做新决定的地方。

## 什么时候用它

你通过输入 `/to-spec` 来调用它；[代理](https://www.aihero.dev/ai-coding-dictionary/agent)不会自行用到它。

当构建的规模超出一个代理[会话](https://www.aihero.dev/ai-coding-dictionary/session)能容纳的范围、必须拆分到多个会话时，就用它。这就是全部触发条件：

| 你所处的位置 | 该运行什么 |
| --- | --- |
| 什么都还没决定 | 先跑 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 已决定，且工作装得进一个[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window) | [implement](https://aihero.dev/skills-implement)：跳过 spec |
| 已决定，且工作跨越多个会话 | `/to-spec`，然后 [to-tickets](https://aihero.dev/skills-to-tickets) |
| 一张 [wayfinder](https://aihero.dev/skills-wayfinder) 地图已经收清 | `/to-spec #<map_issue>` |

## 前置条件

`to-spec` 把 spec 作为 issue 发布，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须先为这个仓库配置一个跟踪器和 triage-label 词汇。两种跟踪器都行：GitHub 这样的真实跟踪器，或者 `.scratch/` 下的本地 markdown 文件，后者无需额外配置即可使用。

## spec 是一份决策记录

spec 之所以存在，是因为上下文窗口会结束。在[拷问](https://www.aihero.dev/ai-coding-dictionary/grilling)过程中，你敲定了许多事情：方案的形状、你反复推演过的选择、以及你刻意拒绝的东西。所有这些都在一场你即将清空的对话里。spec 把它们留住。

所以 spec 不验证任何东西，也不决定任何东西。它用你项目自己的词汇记录你决定了什么，让一个全新的会话可以接手工作而不需要你再解释一遍。如果 spec 陈述了某件你从没说过的事，那就是一个缺陷。

## 接缝先于文字

在写任何东西之前，`to-spec` 会勾勒出该特性将在其上测试的**接缝**，并和你确认。它优先使用已有接缝而不是新建接缝，并选择它能选到的最高接缝。一个变更的理想接缝数量是一。

其他技能稍后会使用这些约定好的接缝。[tdd](https://aihero.dev/skills-tdd) 只在你事先约定的接缝上工作。[code-review](https://aihero.dev/skills-code-review) 对照 spec 评审 diff，所以一个没人同意过的接缝会作为评审发现浮现出来。这两条连接都经过这份文档。这就是为什么你应该在这里认真对待接缝对话，而不是把它留给实现阶段。

## 常见问题

**`/to-prd` 去哪了？**
就是这个技能，在 v1.1 改了名。现在全程使用 "spec" 这一个术语，旧的 `to-prd` slug 已失效，所以要用新名字重新安装。旧词汇被 *spec* 和 *tickets* 这一对取代。spec 是目的地以及固定它的那些决策。[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)是到达目的地的步骤。如果你改变方向，删掉未完成的工单，保留 spec。

**为什么 spec 会拿到 `ready-for-agent` 标签？我不想让代理照着它实现。**
这个标签的意思是"无需再分诊"：文档已完整到代理可以据此工作。它标记的是一个输入，而不是一条工作指令。但是轮询 `ready-for-agent` 的 [AFK](https://www.aihero.dev/ai-coding-dictionary/afk) 代理看不到这个区别。它们会试图一次跑完整个 spec，而不是拾取工单切片。这是该技能被报告最多的问题。在它改变之前，在你的 AFK 代理的提示里明确排除父 spec，或在 `/to-tickets` 跑完后移除该标签。

**为什么不从拷问直接跳到 `/to-tickets`、跳过 spec？**
通常你应该这样做。只有在多会话工作中 spec 才配得上它那一步。它的价值在于工单是一次性的而 spec 不是。每张工单的尺寸刚好装进一个全新的[上下文窗口](https://www.aihero.dev/what-is-the-context-window)，随后被删除或关闭，而 spec 留下来，作为记录工单背后推理的唯一地方。在单会话变更上，这给不了你任何东西，而你还要为一次额外的综合步骤付费，[模型](https://www.aihero.dev/ai-coding-dictionary/model)可能在这一步漂移。从拷问直接进入 `/implement`。

**我刚收清一张 wayfinder 地图。该喂给它什么？**
把主地图 issue 给它，`/to-spec #<map_issue>`，而不是一张张决策工单。[wayfinder](https://aihero.dev/skills-wayfinder) 产出的是散布在地图上的决策，而不是可交付物。`to-spec` 把它们收拢成一份可以直接构建的文档。如果你把地图直接循环进 `/implement`，就丢掉了这一步。

**spec 是给我审阅的，还是只给代理的？**
主要给代理，而且读起来也是那样：完整、稠密、满是引用。读接缝部分和 out-of-scope 部分。在这两处，错误的决定现在抓住最便宜、以后发现最昂贵。确实有人抱怨要通读全文，而且没有摘要模式。但如果 spec 让你感到意外，那是拷问太浅了；不是 spec 太长。

**工单开始之后，spec 要保持冻结，还是让代理改写它？**
没有任何东西让它保持同步。实际上它是你当时所知的一个快照，实现教会你新东西的第一刻它就过时了。工作发布之后把它当作一次性文件。你的 `GLOSSARY.md` 和 ADR 才是打算长期留存的文件。如果你在实现中学到应该长期留存的东西，放到那里，而不是放进一份被编辑过的 spec。

**我的工作是重构或模块边界，不是特性。模板合适吗？**
不太合适，这是一个已知的局限。模板严重依赖用户故事，而用户故事不适合架构性工作。你最终会围绕那些其实是关于接口和不变量的决定，写出没人要的故事。改用 implementation-decisions 和 testing-decisions 部分。把需要留存的架构决策通过 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 记录为 ADR，不要写进 spec。

**它会去跟踪器里查相关的工作，或引用它所遵循的 ADR 吗？**
两个都不会。它会读取并遵循其所触及区域的 ADR，但不会链接它们。它也不会在写之前搜索跟踪器里重叠的 issue，所以一份 spec 可能重复别人已经登记的工作，而且没有任何东西提醒你。如果这个区域很热闹，先自己搜一遍跟踪器。

**`/to-tickets` 读不了我的 spec：一直被截断。**
跟踪器 issue 可能无法完整返回一份很大的 spec，也没有本地副本可以替代。要修复这一点，在 `/to-spec` 和 `/to-tickets` 之间不要[清空](https://www.aihero.dev/ai-coding-dictionary/clearing)或[压缩](https://www.aihero.dev/ai-coding-dictionary/compaction)。在同一个窗口里跑它们，`/to-tickets` 就永远不需要重新拉取 spec。

## 怎样算起作用了

- 它开始动笔，而不是又向你发起新一轮提问。
- 它在动笔前先给你看接缝，并尽量提出最少数量的接缝。
- 它使用你项目的名词，而不是通用的产品管理套话。
- 你记得其中的每一个决定。它没有为了填满某个章节而编造任何东西。
- out-of-scope 部分列的是真实的东西。你拒绝过的那些，往往是页面上最有用的几行。

## 它在链路中的位置

`to-spec` 是主构建链路中的一步，但只在多会话分支上：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

上游，[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 做出这个技能只负责记录的那些决策，一张收清的 [wayfinder](https://aihero.dev/skills-wayfinder) 地图也在这里汇入链路。下游，[to-tickets](https://aihero.dev/skills-to-tickets) 把 spec 切成曳光弹工单交给 [implement](https://aihero.dev/skills-implement) 构建。当你不确定哪个技能或流程合适时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
