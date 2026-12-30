## What it does

`teach` 把你运行它的目录变成一个长期的教学工作区，跨越多个[会话](https://www.aihero.dev/ai-coding-dictionary/session)教你一个主题，以短小自包含的 HTML 课程为形式。

它不从[模型](https://www.aihero.dev/ai-coding-dictionary/model)已有的知识出发教学。它把[参数化知识](https://www.aihero.dev/ai-coding-dictionary/parametric-knowledge)视为不可信。在教学之前，它先找高可信度的资源，记录进 `RESOURCES.md`，并在每节课内引用它们。它还是[有状态（stateful）](https://www.aihero.dev/ai-coding-dictionary/stateful)的。使命、资源、课程和你学过什么的学习记录都以文件形式存在目录里，所以下一个会话从这些文件继续，而不是从上一次对话的残骸继续。

## When to reach for it

你通过输入 `/teach` 来调用它；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自行调用。

当学习本身就是项目时用它：一门语言、一个框架、一个你刚加入的代码库、瑜伽、着色器、一项认证。它不是用来做顺带一句解释的工具。

| 你想要什么 | 用什么 |
| --- | --- |
| 跨数周学习一个主题，会话不断积累 | `teach` |
| 在当前会话里解释一个想法 | 直接问，就在那个会话里 |
| agent 上一条消息没讲明白，想让它重新讲 | [wait-what](https://aihero.dev/skills-wait-what) |
| 打磨你已有的思考，而不是学新材料 | [grill-me](https://aihero.dev/skills-grill-me) |
| 让一个后台 agent 读[一手来源](https://www.aihero.dev/ai-coding-dictionary/primary-source)并留给你一份带引用的文档 | [research](https://aihero.dev/skills-research) |
| 学一个 grilling 中途冒出来的东西，又不想打断 [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) | [handoff](https://aihero.dev/skills-handoff) 到一个教学工作区，在那里 `teach` |

## Prerequisites

`teach` 构建的是一个目录而不是一个文件，且技能假设每个工作区只有一个使命，所以在一个你愿意长期让给单一主题的地方运行它。别放进你正在做的项目。一个独立的仓库是最好的归宿，比全局的 `~/.learnings/` 目录或工作项目本身都好。独立仓库还让你可以提交课程，团队就是这样共享它们的。

那个目录里积累的东西：

| 路径 | 内容 |
| --- | --- |
| `MISSION.md` | 你为什么学这个。其他所有文件都依赖它。如果缺失，`teach` 做的第一件事就是访谈你，直到它不缺为止 |
| `RESOURCES.md` | 它教学所依据的经审核的来源，分为 Knowledge 和 Wisdom（社区）两类 |
| `lessons/*.html` | 编号的课程：教学的基本单元 |
| `reference/*.html` | 压缩的速查表、算法、词汇表：你会反复回来的文档 |
| `learning-records/*.md` | 关于你已证实学到什么的 ADR 式记录，用于决定接下来教什么 |
| `assets/*` | 可复用的组件，从一份共享样式表开始，让课程看起来像一门课 |
| `NOTES.md` | 你声明的教学偏好 |

所有这些都落在你运行 `/teach` 的目录里。

## Storage strength, not fluency

要想的关键词是**存储强度（storage strength）**：长期保持，与之相对的是**流畅感（fluency）**，那种你阅读当下感觉像掌握了、一周后就消失的即时回忆。`teach` 通过合意困难（desirable difficulty）构建前者：检索练习、间隔、交错。知识先行。在那个阶段难度对你不利，因为它消耗你理解所需要的 working memory。随后 `teach` 通过紧的反馈循环操练技能，在那个阶段难度就是工具。

两件事决定你被教什么。**使命**（你想要它的那个具体的现实世界理由）是每一节课的基础。没有它，课程变得抽象，没有任何东西决定接下来教什么。从使命和学习记录出发，`teach` 在你的**最近发展区（zone of proximal development）**内挑下一节课：难到需要付出努力，但不至于远到学不会。

存储强度也是这个技能推回去而不是一味附和的原因。一个需要**智慧（wisdom）**（现实世界判断）的问题会先得到一个尝试性的回答，然后是一个你可以去验证的社区的指引。技能不让你跳过测验。有用户报告说了句"thanks a lot"，被答复说操练还没结束。

## Lessons, references and components

一节**课**是一个自包含的 HTML 文件，短到一次就能读完，紧扣使命，给你一个可触摸的收获。它引用自己的来源，推荐一个值得你自己去读的一手来源，并链接到兄弟课程和参考文档。

你很少回到一节课，但你会回到参考文档。所以课程的短形式（语法表、算法、体式序列、词汇表）属于 `reference/`，而不是埋在引入它的那节课里。

课程由 `assets/` 里的**组件**构成：样式表、测验小部件、模拟器、图表辅助工具。复用是默认。agent 在写一节课之前先读 `assets/`，并从那里已有的东西构建。任何第二个课程可能用得上的新东西，它都写成组件，而不是内联。共享样式表是每个工作区的第一个组件，它让这些课程看起来像一门课，而不是许多无关的页面。

## Common questions

**它把文件放在哪？我的文件最后出现在 `~/.claude/skills` 里。**
在你运行 `/teach` 的目录里（[#377](https://github.com/mattpocock/skills/issues/377)）。

**我留在同一个会话里，还是每节课开一个新会话？**
三种方式都行：留在同一个会话、在新会话里重新调用 `/teach`、或在同一个目录里开一个新会话。每节课都是一次独立的调用。课程状态在文件夹里，不在对话里。常见做法是在工作区开一个新会话，说 `/teach next lesson for <topic>`。

**我怎么知道它教的不是编造的东西？**
光凭技能自己的话，你不知道。你得去读一手来源。`teach` 还没有可靠到可以不加核验地信任，任何构建在 LLM 上的技能都是。这套落地手段（`RESOURCES.md`、每节课内的引用、每节课推荐的一个一手来源）让核验一节课变得便宜。它不消除核验的需要。这种失败发生过：一个学二阶魔方的用户收到了编出来的、根本解不开魔方的拧法序列。遇到那种情况，检查模型、harness、effort 设置和来源。风险在带精确记号的过程性领域最高，在输出可以立即验证的地方最低，比如你能运行的代码。

**测验的正确答案总是第一个选项。**
Sonnet、Opus 和 GLM 上有多人确认，仍未修复。`SKILL.md` 现在要求每个答案字数相同。这移除了另一条线索（正确答案以前是唯一一个推理充分的），但对位置只字未提。一位贡献者测试过针对位置的指令级修复，九节课下来正确答案 33 次里有 33 次仍落在 A 槽（[#335](https://github.com/mattpocock/skills/issues/335)）。所以真正的修复是 `assets/` 里一个打乱答案的测验组件，而不是更好的措辞。在那发布之前，忽略答案位置。你的 `assets/` 目录由你做主，你可以请求一个渲染时打乱的组件作为本地修复。

**它假设我已经懂了某些东西，用了从未定义过的术语。**
这是最常见的真实抱怨。没有评估环节。`teach` 从使命和学习记录推断你的水平，而第一次会话时没有任何学习记录。一位在 wayfinder 管道里运行它的用户说得很直白："It never did grilling to establish my starting point so it made lots of assumptions of what I already knew." 另一位反映课程用了未定义的行话，还有一节关于他硬件的课讲了硬件能做什么，却从没说它不能做什么。两件事有帮助：在第一条消息里说明你的已有知识和空白，当一节课没踩准水准时当场口头纠正，因为纠正会变成一条学习记录并引导下一节。显式的知识评估环节是一个长期 feature request（[#725](https://github.com/mattpocock/skills/issues/725)），不是已发布的行为。

**它做间隔重复吗？它知道什么时候该停止教学吗？**
第一个不做，第二个不可靠。技能围绕间隔和交错设计课程，但没有任何东西安排复习，也没有 Anki 或日历集成。用户经常两样都要。一个相关的缺口是退出标准。正如一位用户所说，`teach` "is good at making the next lesson, but not as good at knowing when to stop and switch to review or real practice." 如果你想要复习或操练而不是新材料，开口要；技能不会主动提出切换。

**它只对代码有用吗？**
不是。被反映的多数用途在编码之外：韩语、日语敬语、钢琴、吉他、桌游设计、OpenSCAD、电影情节、Azure 和 CCNA 认证、大学考试，还有八岁和十岁的孩子拿到了关于密室逃脱和火蝾螈的可打印小书。技能里没有任何东西是编程专属的。使命、资源、最近发展区和操练在任何领域都以同样的方式工作。在代码之内，用户反映价值最大的是熟悉一个陌生的代码库或新团队的技术栈，胜过从零学一门语言。

**我该用哪个模型跑它？**
没有标准答案，且被反映的差异很大。用户反映更高的 [reasoning effort](https://www.aihero.dev/ai-coding-dictionary/effort) 产出比 medium 档更好的课程。有用户用 Copilot CLI 配 Codex 跑同一个技能，得到一张 30 行的 HTML 卡片，而 Claude Code 产出了一整节课。它在 Claude Cowork 里不经修改就能运行，如果你的组织允许你在那里添加技能。如果课程出来很单薄，先换模型、[harness](https://www.aihero.dev/ai-coding-dictionary/harness) 或 effort，再考虑重写你的提示词。

## It's working if

- 在空目录里，它做的第一件事是访谈你为什么想学，而不是直接产出一节课。
- `RESOURCES.md` 比课程先填满，且每节课都指名一个值得你自己去读的一手来源。
- 课程中的断言带外部链接。一节没有任何引用的课，是技能在凭记忆教学。
- 一节课一次就能读完，并让你做到一件以前做不到的事。
- 在文件夹里开一个新会话说"next lesson"，课程继续，而不是重新开始。
- `learning-records/` 在增长，课程不再重复教你已经证实掌握的内容。
- 课程看起来像一门课：它们链接 `assets/` 里的样式表，而不是各自携带自己的。
- 一个需要判断的问题，得到的是指向论坛、subreddit 或课程的指引，而不只是一个答案。

## Where it fits

`teach` 是一个**随时可用的独立工具**。它不是构建链条中的一步，与工程流程不共享任何产物；它在自己的目录里工作，只要你还在学这个主题就一直存在。

它唯一真正的邻居是 [handoff](https://aihero.dev/skills-handoff)。两者合起来回答"如果我被 grilling 到一个我不懂的东西怎么办？"不要停下来学。`/handoff` 到一个教学工作区，在那里用 `/teach` 学，然后回来从停下的地方继续。近处的替代品是 [research](https://aihero.dev/skills-research)，当你想要的不是课程和保持，而是一份带引用的文档时用它。当你不确定哪个技能或流程合适，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你在整套技能里路由。
