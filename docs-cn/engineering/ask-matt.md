## What it does

`ask-matt` 是本仓库中所有技能之上的路由器。你描述自己所处的情境（一个不知从何下手的主意、一堆涌进来的 bug 报告、一个已经跑得太久的 [session](https://www.aihero.dev/ai-coding-dictionary/session)），它会说出适合的技能或技能序列，以及这条序列中人的决策点在哪里。

它只推荐，不执行。它不会盘问你，不会写 [spec](https://www.aihero.dev/ai-coding-dictionary/spec)，不会打开文件，也不会启动它刚点名的技能；你得到的回复就是下一步该输入什么，然后由你来输入。它还是一份手工维护的本仓库技能地图，而不是对你已安装内容的扫描，所以它不会把你路由到你自己的技能或其他作者编写的技能上。

## When to reach for it

你通过输入 `/ask-matt` 来调用它；agent 不会主动使用它。

| 你的情境 | 路由器给出的回答 |
| --- | --- |
| 有一个主意，不知道从哪开始 | 主流程的入口，以及这个构建是否小到可以跳过 spec |
| 来自他人的 bug 和需求 | [triage](https://aihero.dev/skills-triage) 的入口匝道，以及为什么你自己生成的 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) 不该进入它 |
| 两个看起来可互换的技能 | 它们之间的分界线，通常是一条具体的判据而不是口味问题。[grill-me](https://aihero.dev/skills-grill-me) 与 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 的分界在于你是否处于一个工作目录中；[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 与 [wayfinder](https://aihero.dev/skills-wayfinder) 的分界在于工作量是否超出一个 session |
| 一个很长的 session，以及一个关于 [context](https://www.aihero.dev/ai-coding-dictionary/context) 的决定 | 五个选项在阶段边界处的有序树 |
| 你已经选定了一个技能 | 没有什么有用的输出。直接调用那个技能。 |

## Prerequisites

路由器只点名技能，不安装技能。它指向的一切都必须已安装，推荐才有可执行性，而它只认识本仓库中被晋升（promoted）的技能。

依赖跟踪器的路线（triage、`to-spec`、`to-tickets`、`implement`）假定 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 已在仓库中配置好一个 issue 跟踪器。即便此事尚未发生，路由器也照样推荐它们。

## Flows, not skills

这个技能的核心词是 **flow**（流），一条 *穿过* 各技能的路径，而不是单个技能。当你说出你的情境时，路由器会把你放到流上的某一步。这与"这里是匹配你关键词的技能"是完全不同的答案。路由有五种类型，技能本身对它们有完整描述：

- **主流程**，从主意到交付。Grill、spec、tickets、implement（一次一个 ticket，或用 [implement-spec](https://aihero.dev/skills-implement-spec) 并行处理整个任务图），review，然后是 [retro](https://aihero.dev/skills-retro)，它把这次构建学到的东西回馈给 agent 的环境。它有两个分支。一个是 prototype 岔路，用于需要可运行的代码才能定夺的问题。另一个是 spec 与 tickets 的拆分，只有当构建跨多个 session 时才值得付出这个代价。
- **入口匝道（on-ramps）**，针对那些产生工作的情境，最后汇入主流程：涌进来的 bug 报告、坏掉的东西，或者一个太模糊、太大而无法装进一个 session 的工作。
- **代码库健康**，是维护而非功能开发。[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 会扫描代码寻找深化机会，它找到的每一个机会都作为一个主意重新进入主流程。
- **独立技能（standalones）**，不挂在任何流上，可以单独使用：prototype、问卷、研究运行。
- **底层还有一个词汇层**，两份参考文档，当问题出在用词而非流程上时，其他技能会引入它们。

## The phase boundary

这个技能的另一个关键概念是 **phase boundary**（阶段边界）。一个 phase 是 session 内的一段工作（[grilling](https://www.aihero.dev/ai-coding-dictionary/grilling)、实现、QA），两个阶段之间的边界才是"我要拿这个 context 怎么办"这个问题的合法位置。阶段中途没有什么可决定的：继续，或者把剩下的部分拆给 [subagents](https://www.aihero.dev/ai-coding-dictionary/subagent)。

| 选项 | 何时选它 |
| --- | --- |
| **Continue** | 下一个阶段要原样复用这一阶段的成果，或者你还剩有 [smart zone](https://www.aihero.dev/ai-coding-dictionary/smart-zone)。它是唯一能把 session 保留为 [primary source](https://www.aihero.dev/ai-coding-dictionary/primary-source) 的选项，所以先排除它 |
| **`/clear`** | 身后的一切都可丢弃。最便宜的选项，而且如果选错了无法撤销 |
| **[handoff](https://aihero.dev/skills-handoff)** | 有东西必须被带走：新的 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)、新的目录、一位同事、阶段中途分岔出的旁路任务 |
| **Subagent** | 任务的范围收得足够窄，可以在你 [away from the keyboard](https://www.aihero.dev/ai-coding-dictionary/afk) 时运行 |
| **`/compact`** | 以上皆非。它是默认项，这棵树通常到这里就结束了 |

人们常常在两个选项上出错，这正是路由器给出顺序而不只是列表的原因。`/handoff` 看起来像是在 context 窗口之间移动的通用方式，但它不是。它给你的只有可移植性。`/compact` 是树中的最后一个选项而不是第一个，因为排在它前面的四个选项每一个都更便宜或更精确。

## Common questions

**难道就没有一份按正确顺序排列的技能清单吗？**

人们一直在 README 里要这样一份清单。这个技能就是那份清单。一张静态表格会写 `wayfinder → to-spec → to-tickets → implement → code-review → retro`，而对大多数情境都是错的。重要的部分是那些分支：有没有代码库，构建是否跨 session，谈话能否解决这个问题。代价是路由器靠手工维护，所以会落后于仓库本身。`/grilling` 上线很久之后路由器才把它写进去。

**它告诉我一半的技能都没安装。**

这是一个已知 bug，尚未修复。路由器引导你经过的大多数技能都设置了 `disable-model-invocation: true`，这意味着 harness 会把它们排除在注入 agent context 的技能列表之外。agent 把那份列表当作穷尽的，于是报告这些技能缺失。在一个被报告的 session 里，它宣称整个 spec-and-tickets 流都不存在，并改道到裸的 `/grilling` 和 `/tdd`。插件的二十七个技能中有十六个带这个标志，所以这是常见情况而非边缘情况。它们其实已安装。直接输入斜杠命令即可，或者检查 `.claude-plugin/plugin.json`，那才是判断技能是否存在的权威依据。

**它描述了一个技能的行为，但那个技能并不这么做。**

这同样是一个真实存在的 bug，同样未修复。路由器根据它自己对每个技能的一行摘要来回答，而不是读技能本身。一份详细的报告在单个 session 里追踪到三起这样的事，包括仅凭摘要"把会话变成 spec"就建议跳过 [to-spec](https://aihero.dev/skills-to-spec)。路由器从未打开过 `to-spec/SKILL.md`。每一次它都是在用户反驳之后才去核实，从来没有主动核实过。在那里跳过 `to-spec` 付出了真实的代价：少了一次 seam 检查，产出的 tickets 少算了工作量。当路由器对另一个技能做出你准备据以行动的断言时，让它先打开那个 `SKILL.md`。对地图完全没有覆盖的问题也一样，比如是否该用 [plan mode](https://www.aihero.dev/ai-coding-dictionary/agent-mode)：那个答案是 [model](https://www.aihero.dev/ai-coding-dictionary/model) 的推断，而不是这里写下的任何东西。

**为什么它是一大段散文，而不是编号清单？**

这个抱怨是合理的。有一个公开 issue 主张大部分路由是确定性的，叙事体让人难以快速扫读。没有什么阻止你要求压缩形式："直接给我顺序"就能拿到顺序。散文承载的是条件性的部分：那些分支、哪里预期有人来做决定、以及步骤之间何时该 clear 或 compact。一张扁平的清单丢掉的恰恰是这些。

**它能路由我自己的技能或其他作者的技能吗？**

不能。有三个独立的提案要求路由器读取你本地的 `skills/` 目录并从已安装的内容中做推荐。`ask-matt` 不是那样。它是一套技能的手工维护地图，对你自己写的或从别处安装的技能一无所知。

**它让我去编辑一个 SKILL.md。**

这个建议往往是对的，但改动很少能留存。有人问它如何让 [implement](https://aihero.dev/skills-implement) 关闭 tickets，被告知往技能里加一行，随即就看清了问题。`npx skills update` 会覆盖那个文件，而且插件安装是只读的。把长期生效的行为放进你自己的 `CLAUDE.md` 或 `AGENTS.md`，或者在调用时说出来。在提示里做的改动能挺过更新。人们用这个办法把流程指向 Linear 而不是 GitHub，或者问它哪些开放 tickets 可以并行跑。

**它点名了一个我没有的技能，或者漏掉了一个我有的。**

在断定技能消失之前，先去 changelog 查一下改名记录。`writing-great-skills` 改名为 [writing-for-agents](https://aihero.dev/skills-writing-for-agents)，没有别名；`to-prd` 改名为 [to-spec](https://aihero.dev/skills-to-spec)；`pathfinder` 改名为 [wayfinder](https://aihero.dev/skills-wayfinder)。还有四个技能被 outright 退役并入了吸收它们的技能：`ubiquitous-language`、`design-an-interface`、`qa` 和 `request-refactor-plan`。如果它漏掉了你有的技能，那是路由器自身的滞后，如上所述。

## It's working if

- 它以说出该输入什么结尾并就此打住，而不是自己开始干活。
- 它给出的路线会提到在哪里 clear 或 compact context、哪里预期你来 review，而不只是一串技能名。
- 当两个技能相近时，它说该选哪个，以及为什么另一个不适合你。
- 它对另一个技能行为的任何断言，在 trace 里都能看到它读过那个技能的 `SKILL.md`。
- 你能在它给出的回答里认出自己的情境，而不是最接近的某个通用场景。

## Where it fits

`ask-matt` 是一个 **独立路由器（standalone router）**，悬在整个技能集之上。它永远不是链条中的一步。它指向每一条链，其他文档页都链接回它，这样就没有哪一页需要重画那张图。从这里出发，你最常落在 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)（主流程入口），或者 [triage](https://aihero.dev/skills-triage)（涌进来的工作而非你发起的工作的入口匝道）。

它是它所描述的技能之上的一个 [secondary source](https://www.aihero.dev/ai-coding-dictionary/secondary-source)。当路由器与某个 `SKILL.md` 不一致时，以 `SKILL.md` 为准。
