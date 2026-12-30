## What it does

`grilling` 是一个访谈循环，在任何人对计划、决策或想法采取行动之前对其做压力测试。它把主题映射为一棵**设计树（design tree）**：每个决策分叉出挂在它下面的决策，然后逐分支访谈你，直到没有任何假设处于未言明的状态。

它不会一次只问一个问题，也不会一次问完所有问题。每**轮**覆盖整个**边界（frontier）**：所有前置条件已经落定的决策，仅此而已。两个互相依赖的问题绝不会出现在同一轮；一个还悬在未决答案上的问题属于后面某轮。你的回答落定决策，边界向外推进，下一轮追问因此被解锁的问题。十三个问题通常落在大约三轮里，而不是十三轮。

## When to reach for it

输入 `/grilling`，或者当任务合适时 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 会自行调用。它是 grilling 家族中唯一 model-invoked 的 [skill](https://www.aihero.dev/ai-coding-dictionary/skill)，所以你很少亲手输入它。通常是你输入过的某个技能替你运行它。

直接输入 `/grilling` 得到的就是纯访谈，别无其他。想要更多的话：

| 你的情况 | 用什么 |
| --- | --- |
| 你不在一个工作目录里 | [grill-me](https://aihero.dev/skills-grill-me)：同样的[会话](https://www.aihero.dev/ai-coding-dictionary/session)，挂在一个 agent 永远不会自行触发的名字下 |
| 你在一个工作目录里 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)：同样的会话，边走边写 `GLOSSARY.md` 和 ADR |
| 一件事大到一次会话装不下 | [wayfinder](https://aihero.dev/skills-wayfinder)：它画出一张地图，在决策工单里运行 grilling |
| 一个谈话解决不了的问题：某样东西该长什么样、什么感觉 | [prototype](https://aihero.dev/skills-prototype)：构建用完即弃的版本，然后回来 |
| 你自己写的一个需要访谈的技能 | 从它里面调用 `/grilling`，而不是另写一套访谈 |

## The round, the frontier, and who decides

这个技能建立在三个观念上。

**设计树**是对主题的建模：挂着子决策的决策。**边界**是所有前置条件都已落定的决策集合：agent 此刻唯一能问的问题。一**轮**是一个边界的完整提问和完整回答。

一轮之内，每个问题都有固定格式：一个 `❓` 加编号和标题，然后是正文，然后是 agent 的推荐答案，单独放在一个 `➡️` 行上。这个格式让你按编号回答一整轮（"1 同意，2 第二个选项，3 不同意，理由是……"），而不必把问题引述回来。这个格式有一个已知问题：推荐答案有时是在*反驳*问题本身的措辞，此时同意推荐意味着对问题回答"不"。发生这种情况时，按推荐作答，并说明这一点。

设计的另一半是事实与决策的分工。事实归技能自己管。当一个边界问题需要[环境](https://www.aihero.dev/ai-coding-dictionary/environment)能确定的东西时，agent 会派出一个 [sub-agent](https://www.aihero.dev/ai-coding-dictionary/subagent) 去查，而不是问你。决策归你，agent 必须等待。一个运行 `grilling` 的 agent 如果自己回答了自己的决策，它就破坏了这个技能。边界清空时会话结束。随后 agent 会等你确认达成了共识，然后才对你同意的内容采取行动。

边界有一个限制。agent 凭判断选择边界，不从图上计算它。所以它可能把两个问题放进同一轮，之后才发现其中一个的答案本应改变另一个。唯一的防护是告诉他。那会在下一轮重新打开受影响的分支。

## What lives here and what lives in the wrappers

本页讲的是机制。包装技能的页面回答人们最常问的问题。

| 问题 | 在哪里回答 |
| --- | --- |
| 树、边界、轮次、问题格式、事实与决策 | 本页 |
| 一次会话该跑多久、遇到谈不出来的问题怎么办、如何避免一味点头 | [grill-me](https://aihero.dev/skills-grill-me) |
| 什么写进 `GLOSSARY.md`、什么成为 ADR | [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |

## Common questions

**能回到一次只问一个问题的模式吗？**
可以，而且相当一部分用户就是这么用的。把这句加进你的全局 `CLAUDE.md`：

```
When grilling, ask one question at a time.
```

并非所有人都偏好按轮提问的默认。阅读较慢的人、用第二语言工作的人、用顺序格式帮助自己专注的人，都反映一次一个更合适。这个退出选项是受支持的设置，不是变通方案。

**`/batch-grill-me` 去哪了？**
并进了这个技能。按轮提问曾短暂地作为一个独立技能发布，随后移入 `grilling` 本身，于是所有构建在这个原语上的东西（`grill-me`、`grill-with-docs`、`triage`、`wayfinder`）同时获得了它。没有单独的 `batch-grill-me` 可装，也没有单独的顺序技能；上面那行 `CLAUDE.md` 就是回到一次一个的路。

**一轮问题一起问，难道不会丢掉我前面的回答本应引出的问题吗？**
这是对轮制最常见的质疑，边界就是对它的回答。一轮只包含互不依赖的问题，所以一轮里的任何答案都不可能使同轮的另一个问题失效。你的答案仍然会改变之后的内容，因为 agent 每一轮都从头推算。你确实会失去一些东西，但比"所有问题一起问"所暗示的少。参见上文边界的限制。

**它问完问题就开始构建了。**
确认门就是为这个准备的。技能在你确认共识达成时才算完成，而不是在边界清空时。较弱更快的[模型](https://www.aihero.dev/ai-coding-dictionary/model)仍然会跳过确认门。用户反映这种情况多发生在低 effort 或非前沿模型上，它们把"访谈到达成共识"坍缩成几个问题加一份提纲。如果你的模型也这样，可靠的修复是在你自己的 `AGENTS.md` 或 `CLAUDE.md` 里加一行，告诉 agent 未经许可不得实现。

**它自己回答了本该问我的问题。**
那是这一次运行的 bug，也正是技能文本把事实与决策分开的原因。它最常发生在另一个技能运行 `grilling` 去解决一张工单时，agent 把那个任务当成了继续前进的许可。同样的约束也是没有异步模式的原因。有人请求过一种变体：读一个 GitHub issue，发一份汇总的决策备忘，但那是另一个技能，因为一场没人回答的 grilling 会话产出的是 agent 的观点，而不是你的。

**能限制问题的数量吗？**
不能，上限被有意排除在范围之外。有的计划三个问题就够，有的需要五十个；固定的天花板要么截断难的情况，要么在简单情况里显得武断。预想的控制手段是普通语言：让它收尾，或者停下来就地接受计划。如果会话拖得过长，原因通常是范围太大；把工作拆开，逐块 grilling。

**我单独安装了 `grill-me`，但没有任何反应。**
`grill-me` 是一个单行技能，它的全部内容就是"运行一次 `/grilling` 会话"，所以它也需要安装这个技能。`grill-with-docs` 同理，它还额外需要 [domain-modeling](https://aihero.dev/skills-domain-modeling)。整套安装可以避免这个问题；选择性安装就得连原语一起装。

**`grill-with-docs` 运行了，但它从未加载 `grilling`。**
这是一个真实的 bug，仍未修复，用户在各个 [harness](https://www.aihero.dev/ai-coding-dictionary/harness) 和模型上都有反映。一个技能点名另一个技能并不一定可靠地让那个技能加载，而 `grill-with-docs` 点名了两个。症状是会话一次性问完所有问题、没有任何推荐答案。那说明模型在即兴编一场访谈，而不是运行这一场。直接问 agent 它是否加载了 `grilling` 和 `domain-modeling`，通常能恢复。

## It's working if

- 一轮以编号列表的形式到达，每个问题的推荐答案在单独的 `➡️` 行上，你能按编号回答整轮。
- 一轮中的任何问题都不需要同轮另一个问题先被回答。
- 后面的轮问出了第一轮不可能问出的东西。
- 它自己去查事实（读文件、派 sub-agent），而不是问你一个它本可以自己查明的问题。
- 它在结束时停下来，请你确认共识已达成，而不是直接开工。
- 问题数量保持高，轮数保持低。

## Where it fits

`grilling` 是一个**原语**，不是你排进日程的一步：访谈技术的唯一权威来源，集中放在一处，于是每个需要访谈的技能都调用它而不是另造一个。[grill-me](https://aihero.dev/skills-grill-me) 和 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 是它的两个 user-invoked 前门，而 `grill-with-docs` 是主构建链的起点，位于 [to-spec](https://aihero.dev/skills-to-spec) 之前。[wayfinder](https://aihero.dev/skills-wayfinder) 运行它来解决决策工单，[triage](https://aihero.dev/skills-triage) 用它把一份模糊的报告 grill 成可用的报告，[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 在你选定一个待加深的目标后用它走一遍树。当你不确定哪个入口合适，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。
