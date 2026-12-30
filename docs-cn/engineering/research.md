## What it does

`research` 通过阅读掌握答案的来源来回答一个问题，然后在仓库里留下一份带引用的 Markdown 文件。它只从**[primary source](https://www.aihero.dev/ai-coding-dictionary/primary-source)**（官方文档、源代码、spec、第一方 API）取材。它把每一个论断追溯回拥有该论断的来源，所以当某个 API 的官方文档可以直接访问时，它不会照搬某篇博客对该 API 的转述。

它不在对话里直接回答你。输出是一个文件，写在仓库存放这类笔记的地方，每个论断都带一条链接。你得到的是一份可以反应、可以交给另一个 agent、也可以丢弃的文档，而不是一个在 [session](https://www.aihero.dev/ai-coding-dictionary/session) 结束时就消失的答案。

## When to reach for it

输入 `/research`，或者当任务变成阅读跑腿活时，[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 会自动使用它。

当下一步是*从工作目录之外弄清楚某件事*（某个第三方 API 如何表现、某个 spec 怎么说、某个版本声明是否成立），而你又不想让自己的线程停下来做阅读时，就用它。你需要什么，决定用哪个技能：

| 你需要什么 | 使用 |
| --- | --- |
| 一个决策正在等待的外部事实 | `research` |
| 一个*与你共同做出*的、通过访谈形成的决策 | [grilling](https://aihero.dev/skills-grilling) |
| 一个持久的架构决策，写入 `GLOSSARY.md` 和 ADR | [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 想知道某个方法在你的代码库里是否可行 | [prototype](https://aihero.dev/skills-prototype) |
| 一个大到一个 session 装不下的计划 | [wayfinder](https://aihero.dev/skills-wayfinder) |

`research` 和 `grill-with-docs` 的分界线是**产出物的保质期**。研究产出短效事实，比如"这个库的鉴权机制截至本周是怎么运作的"。ADR 记录的是一个你会长期保留的决策。如果你要产出的是一个决策而非事实，那你是在 [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling)，不是在 researching。

## Delegated legwork

阅读以**后台 agent** 的方式运行。它把每个论断追到 primary source、写出一份 Markdown 文件并汇报结果，期间你可以继续工作。研究是可以委派出去的跑腿活，不是可以外包出去的思考。你拿到一份可以用来 grilling、规划或设计的文档，而决策仍然由你来做。

没有任何机制阻止这个后台 agent 再派生一个自己的后台 agent。这是该技能记录得最充分的问题。

文件放在哪里由仓库决定，而不是技能。它遵循仓库中已有的任何笔记存放惯例。如果没有，它会选一个合理的位置并告诉你。每次运行只写一个文件。

## Common questions

**它又派生了一个 research agent，这是应该发生的吗？**

不是。这是一个未修复的 bug，[issue #530](https://github.com/mattpocock/skills/issues/530)。技能告诉调用方启动一个后台 agent，但没有限制 agent 类型。于是调用方派生出一个 `general-purpose` agent，它拥有 `Agent` 工具和相同的指令，于是又照着执行了一遍。一位报告者测量到单个研究任务在三次重叠的运行里消耗了约 45 万 [token](https://www.aihero.dev/ai-coding-dictionary/token)，而且重复的那份在用户看不见的地方半小时后才结束。这也发生在 Claude Code 之外。用户确认在 Codex 配 GPT-5.6-sol 时同样出现了嵌套。目前没有已发布的修复。用户给自己的安装副本打了补丁，加了一行指令：如果自己已经是一个 [subagent](https://www.aihero.dev/ai-coding-dictionary/subagent)，就亲自完成这项工作。这有帮助，但它只是一条指令，不是结构性修复。调用技能之后，请盯着你的后台任务列表，把重复的那个停掉。

相反的失败也会发生。如果你的全局指令禁止 agent 再次委派工作，后台 agent 会拒绝这个任务，而技能不会做任何事也不告诉你。

**文件应该放在哪，要不要提交到 git？**

技能把文件放在仓库已用于存放笔记的地方，对此没有更多意见。社区的观点基本已经定型：保留 ADR，不保留 research 文件。在这个问题上，一个 Discord 帖子说得最清楚："ADR 要留。其他东西做完就归档或删除。否则它就变成工作的残渣，而且当你已经偏离了当初的 spec/research 时，还会毒化将来对仓库的阅读。"一份 research 文件记录的是它写下的那天为真的东西，所以过时的文件比没有更糟。总体来看，这些文件不属于 git，也没有一个标准归宿。人们改用 Obsidian、一个独立的知识仓库，或 issue 跟踪器。

**什么样的算"高可信"的 primary source，由谁决定？**

由[模型](https://www.aihero.dev/ai-coding-dictionary/model)决定。技能只列出符合条件来源的*种类*（官方文档、源代码、spec、第一方 API），没有白名单，没有域名门槛，也没有验证环节。这是技能最初被提出时最响亮的反对意见，而且至今没人公开回答过它："五个研究 subagent 指向垃圾信息，只会让你更快得到五个自信的错误答案。你到底怎么把关什么算高可信来源？"你唯一的保护是每个论断上的引用。随手挑两三条点进去。如果它们落到的是对某个东西的转述而非那个东西本身，这次运行就失败了。

**后面的 session 会复用前一次运行的成果吗？**

不会。没有任何机制自动加载过去的 research 文件。文件留在仓库里，直到某个人或某个技能指向它。这是设计早期最有力的质疑："价值在于这份 markdown 成为 agent 之后再读的 context，而不是抓取本身。一个只写一次的死文件不过是花哨的搜索。"已发布的技能没有解决这个问题。实践中，只有当你亲手把它喂给下一步时它才有用：附到一份 spec 上，引用进一个 [grilling session](https://www.aihero.dev/my-grill-me-skill-has-gone-viral)，或者让一个 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) 指向它。

**为什么不直接让 agent 去读文档？**

可以这么做，而一段两行、清楚说明这一点的 prompt 正是这个技能所取代的旧做法。这个技能给了你 prompt 给不了的两样东西。它在后台运行，所以你 session 的 [context](https://www.aihero.dev/ai-coding-dictionary/context) 保持干净。而且 primary-source 约束和带引用的文件输出每次都一样，不取决于你怎么措辞 prompt。与某个 [harness](https://www.aihero.dev/ai-coding-dictionary/harness) 自带的 deep-research 模式相比，差别在于文件和 primary-source 规则，而不在搜索本身。如果一个小问题上两行 prompt 就够用，就用两行 prompt。

**它什么时候停止阅读？**

这个技能没有停止判据。这表现为两个看似相反、实则同源的抱怨：agent 挖得过深，以及 agent 覆盖面很广却漏掉了真正重要的那一个细节。一位从业者这样概括："deep-research 类技能有时挖得太深。而让 agent 去 research 通常导致遗漏关键细节。"范围必须由你来设定。一个窄的、可回答的问题（一个 API、一种行为、一个版本声明）的结果，远好于"研究一下 X"。

**`/wayfinder` 创建了 research ticket，要我自己去解决它们吗？**

不用，它现在会替你触发。在 v1.1 之后尚未发布的变更中，一次 charting 会话会为每张 research ticket 派生一个 `/research` subagent，并并行运行它们。每个 subagent 把发现记录在一个一次性的 `research/<name>` 分支上，并附上来自 ticket 的 [context pointer](https://www.aihero.dev/ai-coding-dictionary/context-pointer)。Research ticket 是 wayfinder 的"每个 session 一张 ticket"规则唯一的例外，因为它们是 [AFK](https://www.aihero.dev/ai-coding-dictionary/afk) 的：没有任何东西在等你。一个已知问题：之后删除该分支会弄断 ticket 里的 context pointer。

## It's working if

- 你自己的 session 继续向前。如果你坐着看它阅读，那委派就没有发生。
- 恰好出现一个新后台任务。第二个名字几乎一样的任务就是那个嵌套 bug。
- 出现一个新 Markdown 文件，位于仓库已经用来放笔记的目录，并且 agent 告诉了你路径。
- 文件里的每个论断都带链接，随机点开两条能落到官方文档、spec 或源文件本身，而不是某人写的转述。
- 仅凭这份文件，你就能做出之前卡住的那个决策，不必亲自回到原始来源。

## Where it fits

`research` 是一个随时可用的独立技能。它为思考类技能提供输入，本身不是构建链中的一步。你要把它的文件*带进*流程。[grilling](https://aihero.dev/skills-grilling) 和 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 在手头已有事实时能提出更锋利的问题，[to-spec](https://aihero.dev/skills-to-spec) 也能对照它做综合。[wayfinder](https://aihero.dev/skills-wayfinder) 是唯一直接调用它的技能：它用 `/research` subagent 解决地图上的每张 research ticket。至于整张地图，见 [ask-matt](https://aihero.dev/skills-ask-matt)。
