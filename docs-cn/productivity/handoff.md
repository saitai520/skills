## What it does

`handoff` 把你所在的对话压缩成一份**交接文档**：一个 markdown 文件，写到操作系统的临时目录而不是工作区里，一个全新的 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 读它就能接手工作。

它给你的是**可移植性**，不是压缩，所以这个技能比听起来更窄。只有当工作必须*移动*时你才需要一个文件：到一个新的 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)、一个新目录、一位同事，或一个你想分叉出去的旁支任务。如果没有东西在移动，你就不需要 handoff。留在同一个[会话](https://www.aihero.dev/ai-coding-dictionary/session)里时，`/clear`、一个 [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent) 和 `/compact` 覆盖了常规的阶段收尾场景，而且 `/compact` 覆盖的次数比这个技能多。

## When to reach for it

你通过输入 `/handoff` 来调用它；agent 不会自行调用。附带说明下一个会话的用途，技能会为那个目的写文档。

触发条件有四个，只有四个：

| 场景 | 为什么需要文件 |
| --- | --- |
| 更换 harness（Claude → Codex） | 新 harness 看不见旧的[上下文](https://www.aihero.dev/ai-coding-dictionary/context) |
| 换到另一个目录或仓库 | 原型目录是最常见的情况 |
| 把工作交给一位同事 | 他们需要一个能读的东西 |
| 分叉阶段中途发现的旁支任务 | 你继续工作；第二个 agent 接走分叉 |

其他任何情况（同一个 harness、同一个目录、[grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 结束后进入实现），都用 `/compact`。[ask-matt](https://aihero.dev/skills-ask-matt) 有阶段边界上全部五个选项的有序决策树。

## Branching is the use people skip

这个技能的描述读起来像会话恢复：写一份摘要，在这里结束，在那里继续。那样读的话，它像一个更差的 `/compact`，于是人们跳过它。分叉场景才是值得了解的那个。你**留在自己的会话里**，把积累的上下文的一份副本交给一个并行工作的第二个 agent。

经由 [prototype](https://aihero.dev/skills-prototype) 的绕行用的就是它。你深陷一场设计对话，撞上一个只有跑起来的代码才能解决的问题，又不想把已经铺好的这条线索花在查明它上。交接给一个 prototype 会话，拿到答案，把答案带回来，在原来的线索里引用它。工作跨过去又跨回来两次，你的原对话保持活跃，你什么都不用重新解释。

阶段边界上的五个选项里有三个各自保住不同的东西：`/compact` 保住你的意图，`/clear` 什么都不保，`/handoff` 保住工作移动的能力。

## What travels, and what doesn't

文档携带活跃的线索（什么正在进行、为什么、接下来是什么），外加一个**建议技能**部分，指名下一个 agent 该调用什么。技能在写文件之前会隐去密钥。

它有意不携带任何已经写下来的东西。文档按路径或 URL 引用 spec、计划、ADR、issue、commit 和 diff，从不复制它们。这让文件保持小，也让已落定的细节留在一处，而不是留两份会漂移的副本。

## Common questions

**Handoff 还是 compact？**
`/compact`，除非有东西在移动。停留在同一个任务上是 compact，不是 handoff。当 harness 和目录都不变、你又要留在环里时，阶段边界树大多数日子都终结在 `/compact`。`/handoff` 并不摘要得更好。它的优势是产物是一个你能带去 `/compact` 够不着的地方的文件。

**那 compact、clear 和 handoff 的实际区别到底是什么？**
每个保住的东西都不同。`/compact` 压缩当前上下文并在一个新窗口继续，你的意图得以存活。`/clear` 清空窗口，从零开始。当你身后的一切都可弃时这是正确的，如果不是，你无法撤销。`/handoff` 写一份可移植的文件，工作因此能在移动到别处后存活。三者都是把**[一手来源](https://www.aihero.dev/ai-coding-dictionary/primary-source)**（对话的原貌）转成**[二手来源](https://www.aihero.dev/ai-coding-dictionary/secondary-source)**（它的摘要）。只有"继续"不做这个转换，所以你先排除它。

**我的 handoff 文件去哪了？**
它写到临时目录，这是这个技能被反馈最多的问题。技能把它解析为 `$TMPDIR`，否则 `/tmp`（Windows 上是 `%TEMP%`），但路径很长。移动之前先要回路径并保存下来。用临时目录是有意的，因为 handoff 是一份在途的文档，不是你维护的产物。临时目录也不持久，下一个问题会解释这一点。

**我的 handoff 在两次会话之间消失了。**
有些环境会在会话之间清空临时目录（Codex 是被反映的案例），一次重启会清空 `/private/tmp`。如果下一个会话不在一小时内开始，或者将在另一个 harness 下开始，文件一写完就自己把它拷到持久的地方。对文档*指向*的任何东西也一样：如果交接引用了临时目录里的其他文件，下一个 agent 无法跟上它。

**我怎么把它实际交给下一个 agent？**
打开新会话，把路径指给它：读这个文件，然后继续。指向文件，而不是把摘要粘贴进一条 shell 命令。当你把一个含反引号或 `$(...)` 的摘要插值进 `claude "<summary>"` 时，shell 会把它弄坏。常见结果是静默截断而不是报错，于是新 agent 带着一份不完整的简报开工，而没有任何东西告诉你这一点。

**这和 `/branch`、`--fork-session` 或内置的 `/handoff` 一样吗？**
相似，不相同。`/branch` 不是这里发布的技能；`/handoff` 是规范名称。一个 fork 继承上下文的精确副本；这个技能产出的是面向一个明确下一任务的*定向*压缩，落在一个文件里。在 fork 够用的地方（同一台机器、同一个 harness、同一个目录），fork 更省事。当目的地是 fork 去不了的地方时，文件是更好的选择。

**什么时候该放进 `CLAUDE.md` 而不是这里？**
问它下个月是否还成立。`CLAUDE.md` 是关于项目的常驻上下文，无论是否相关都会加载进每个会话。Handoff 关于一件正在进行的具体工作，工作落地后就没用了。如果你在反复解释同一个事实，它属于 `CLAUDE.md`。一个半完成的任务属于 handoff。

**它只抓"是什么"，抓不到"为什么"。**
这个批评很公允，人们也常提。两件事有帮助。附带说明（告诉它下一个会话是干什么的），技能就会保住与*那个*相关的推理，而不是把它抹平。还要留意会话从未验证过的自信断言，比如"X 还没构建"或"Y 已完成"。文档带日期，并告诉下一个 agent 行动前先查分支、PR 和 issue，但一个写成事实的信念仍然可能成为后续一切的错误前提。交接之前自己读一遍文档，把你只是假设的东西降级。

**为什么它是一个技能而不是斜杠命令？**
两种都行；适合的场景不同。作为技能，它和这里其他一切走同一条安装路径发布和更新，这让它可以共享。阻止 agent 自行触发它的是它的 frontmatter，不是机制本身。

## It's working if

- 文档只占对话的一小部分，且 spec、issue 和 diff 在其中以路径和 URL 的形式出现，而不是被复制的文本。
- 你可以在不打开原会话的情况下冷读它，并知道接下来做什么。
- 新 agent 直接开工，而不是要求你重新解释一遍背景。
- 分叉场景里，你回到原会话时它没有变化。
- 建议技能部分指名的，正是你自己也会去调用的那个技能。
- 其中没有任何东西是密钥、token 或密码。

## Where it fits

`handoff` 是一个**随时可用的独立工具**。它在会话之间工作，而不在构建链条之内。它是一个窄工具，你会比阶段边界上的其他四个选项用得少。它最近的邻居是 [prototype](https://aihero.dev/skills-prototype)，因为原型住在自己的目录里，出去再回来的这一趟正是这个技能为之存在的动作。当你站在边界上，不确定该继续、清空、交接、委派还是压缩，[ask-matt](https://aihero.dev/skills-ask-matt) 有给这五个排序的树，也能把你路由到其余技能。
