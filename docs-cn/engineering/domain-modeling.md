## What it does

`domain-modeling` 在你设计的过程中构建和打磨项目的**统一语言（ubiquitous language）**。它会质疑与词汇表冲突的术语，在你用词模糊时要求一个精确的词，并用具体场景检验一个关系，直到边界完全明确。

它是**主动**的纪律，不是被动的。任何技能都可以读 `GLOSSARY.md` 来借用它的词汇。这个技能用于你*改变*模型的时候，这也是它会打断你的原因。它在你敲定一个术语的那一刻就把它写入 `GLOSSARY.md`，就在对话进行之中，而不是在最后产出一份整齐的词汇表。最后才写的词汇表只是对一个[会话](https://www.aihero.dev/ai-coding-dictionary/session)的总结；边谈边写的版本才是会话的产出。

## When to reach for it

输入 `/domain-modeling`，或者在任务匹配时由 agent 自动调用。实际上，自动调用是这个技能最薄弱的环节。当 `grill-with-docs` 或 `wayfinder` 要求加载它时，[模型](https://www.aihero.dev/ai-coding-dictionary/model)常常加载了 `grilling` 却跳过这一个。如果一次 [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 会话跑完了，而 `GLOSSARY.md` 到最后没有任何变化，那就是发生了这种情况。请在调用另一个技能的同时按名字显式调用它。

当*用词*本身是问题时，就该用它：

| 情况 | 做法 |
| --- | --- |
| 两个人对 "cancellation" 的理解不同 | `domain-modeling`：选出规范术语，把另一个列入 `_Avoid_` |
| "Account" 在三个文件里承担三种职责 | `domain-modeling`：把它拆分为 Customer 和 User |
| 你刚做了一个难以逆转的架构选择 | `domain-modeling`：如果这个选择够格，它会提议写一份 ADR |
| 模块的*形状*是问题所在：接缝放在哪里，接口有多深 | [codebase-design](https://aihero.dev/skills-codebase-design) |
| 你想在动工之前把整个计划盘问一遍 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，它在底层驱动这个技能 |
| 你只想查一个术语，而不是改它 | 什么都不用。去读 `GLOSSARY.md`。它就是一个文件。 |

## Prerequisites

事先不需要任何东西。这个技能会写入两个位置，并且都是按需创建：

- 仓库根目录的 **`GLOSSARY.md`**。当你敲定第一个术语时创建。如果仓库根目录有 `GLOSSARY-MAP.md`，术语则写入该映射指向的各个上下文自己的 `GLOSSARY.md`。
- **`docs/adr/`**。当第一份够格的 ADR 出现时创建。

开始之前不需要任何东西存在，技能也不会提前创建任何东西。

## Two artifacts, two bars

词汇表和 ADR 有不同的门槛。这个技能带来的大多数麻烦都源于把两者混为一谈。

| | `GLOSSARY.md` | `docs/adr/NNNN-slug.md` |
| --- | --- | --- |
| 存放 | 术语。一个东西**是什么**，一到两句话，被否决的同义词列在 `_Avoid_` 下 | 一个决策，一到三句话：背景、选择、理由 |
| 写入门槛 | 一个模糊的术语变成了规范术语 | **三条同时满足**：难以逆转、没有背景会令人意外、是真实权衡的结果 |
| 写入时机 | 边谈边写，术语敲定的那一刻 | 提议，而不是默认执行 |
| 绝不存放 | 实现细节、[spec](https://www.aihero.dev/ai-coding-dictionary/spec)、草稿纸、一般编程概念 | 本次会话做出的每个选择的流水账 |

ADR 的三条检验只要有一条不满足，就没有 ADR。容易逆转的决策反正会被逆转；不令人意外的决策没有人会问；没有真实备选项的决策记录的只是你做了显而易见的事。

`GLOSSARY.md` 的规则最重要，因为它是实践中最先失守的那条。**它是词汇表，除此之外什么都不是。**不加约束的话，模型会把"写入 `GLOSSARY.md`"当成保存你给出的每一个答案的许可，文件就变成了流水账式的 spec。这是多个模型上都被反复报告的、这个技能最常见的问题。

## Cross-referencing, and where it stops

当你陈述某个东西如何工作时，技能会检查代码并指出任何矛盾。*"你的代码取消的是整个 Order，但你刚说可以部分取消，哪个是对的？"*技能会让语言和代码公开地达成一致，然后才改动其中任何一方。

它只交叉引用**代码**、已提交的 `GLOSSARY.md` 和 ADR，此外什么都不查。它不会搜索你的 issue tracker。如果你的团队几个月前在一条已关闭的 issue 里争论并敲定过一个命名冲突，技能仍会当作新问题重新提出。修复这个问题有[一个 open request](https://github.com/mattpocock/skills/issues/717)。在那之前，变通办法是把指令放进你自己的 `docs/agents/domain.md`，技能本来就会读它。

## Common questions

**我的 `GLOSSARY.md` 有 500 行。1000 行。3000 行。我该怎么办？**
篇幅只是症状。原因是这个文件吸纳了本不属于词汇表的实现细节和决策。修复办法是一条直接的指令：`/grill-with-docs make my GLOSSARY.md more concise and remove any implementation details from it`。对一个臃肿的文件跑这条命令，大部分内容都会被清掉。只有在文件精简之后、而且仍然覆盖着两个读者不想同时装在脑子里的领域时，才用 `GLOSSARY-MAP.md` 拆分它。拆分一个臃肿的文件只会得到几个臃肿的文件。技能在这方面的指引还不足以从源头上阻止增长，跟踪这个问题的 issue 仍然 open。

**我需要一个 `GLOSSARY.md` 还是一个 `GLOSSARY-MAP.md`？**
从单个 `GLOSSARY.md` 开始。数的是 [bounded context](https://martinfowler.com/bliki/BoundedContext.html)，不是包：一个有二十个包的 monorepo 也可以共享一种语言。当同一个词在仓库的两个部分含义不同、而且两种含义都成立时，再换成 `GLOSSARY-MAP.md`。要做拆分，运行 `/domain-modeling split GLOSSARY.md by bounded context`。每个上下文得到自己的 `GLOSSARY.md`，根目录的映射文件链接到它们。

**为什么是 `GLOSSARY.md` 而不是 `CONTEXT.md`？**
在 1.3.0 之前它叫 `CONTEXT.md`（以及 `CONTEXT-MAP.md`）。这个文件是词汇表，除此之外什么都不是，所以 `GLOSSARY.md` 这个名字说明了这一点，而且正如一位读者所说，"with ai agents everything is [context](https://www.aihero.dev/ai-coding-dictionary/context)"。如果你的仓库还有 `CONTEXT.md`，重新运行 `/setup-matt-pocock-skills`：它会提议 `git mv` 这个文件并更新 `docs/agents/domain.md`。这套技能里的每一个都在找 `GLOSSARY.md`，保留旧名字意味着给它们全部打补丁。

**`/ubiquitous-language` 去哪了？**
它被移除了，而且没有被标记为 deprecated。它的职责并入了 `domain-modeling`，后者持续维护整个模型，而不是从一次对话里倒出一份词汇表。词汇的强制执行现在更重要了，而不是更不重要。它在 grilling、triage 和 mapping 的底层运行，而不是作为一个你得记着跑的独立步骤。

**怎么为一个没有任何词汇表的代码库建立词汇表？**
明确地要求，而不是等着它慢慢积累。`/grill-with-docs help me scaffold my existing repo with a GLOSSARY.md` 是文档记录的路径。预期会经历一轮漫长的盘问。有用户报告在被盘问了 50 多个问题之后文件才成形。靠偶发使用来积累词汇表，在 brownfield 仓库上实在太慢。

**我能保留领域模型、但使用自己的 ADR 格式吗？**
目前做不到干净地做到。词汇表的一半和 ADR 的半个打包在同一个技能里，所以一个已有成熟 ADR 约定（不同模板、不同位置、不同命名）的团队会得到与自家规范冲突的指令。目前的选项是：把技能复制到本地再修改，或者在你仓库自己的 agent 文档里覆盖 ADR 约定。把两者拆开有[一个 open request](https://github.com/mattpocock/skills/issues/557)。

**词汇表真的物有所值吗？它多了一个要评审的产物，还会过时。**
有时确实不值。DDD 离实现越近越没用。收益在上游，在命名和概念对齐上，而不是在聚合和分层仪式上。同义词控制重要的是命名边界处：模块名、表名、状态枚举、issue 标题、CLI 命令。在普通的行文里重要性低得多。还有一种反对意见：领域术语只是压缩了*已经共享这些术语的人之间*的沟通，而 agent 对平实的英文描述给出的回应是一样的。按这种看法，词汇表的价值在于让你和你的评审者与 agent 正在做的事保持一致，而不是让 agent 变得更好。一天就能完成的小项目，跳过它。还有，一份未经评审、由 agent 撰写的词汇表比没有更糟：它会充满自信的断言，而后续会话会把它们当作事实。

**它能替我把模糊的 prompt 转换成领域语言吗？**
不能，也没有做这样一个技能的计划。一个你自己都不理解的领域语言，写下来也没有意义。这个技能在你已经有理解之后强制精确；它不会发明你没有的词汇。相关的陷阱是只使用领域词汇而不做建模。正确的名词套在错误的概念上，产出读起来正确、实际却不正确的东西。

## It's working if

- 它在你说到一半时停下来，问你说的是两个东西中的哪一个，而不是自己挑一个继续往下走。
- `GLOSSARY.md` 在对话**进行中**变化，而不是在结尾一次性爆发。
- 它拒绝为一件你明天就能撤销的事写 ADR，并且指出三条检验中哪一条没通过。
- 新条目用一到两句话定义一个东西*是什么*，并在 `_Avoid_` 下列出你要放弃的词。
- 当你的代码和你的句子不一致时，它把你的代码引用给你看。
- `GLOSSARY.md` 变短的次数和变长的一样多。

## Where it fits

`domain-modeling` 是一个**模型调用的参考（model-invoked reference）**，它在其他技能*底下*运行的次数，多于它独立运行的次数。[grill-with-docs](https://aihero.dev/skills-grill-with-docs) 通过一次 [grilling 会话](https://www.aihero.dev/my-grill-me-skill-has-gone-viral)驱动它，[wayfinder](https://aihero.dev/skills-wayfinder) 在绘制地图时加载它，[triage](https://aihero.dev/skills-triage) 用它让 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) 保持在项目自己的措辞里，[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 在决策敲定时调用它。它最近的兄弟是 [codebase-design](https://aihero.dev/skills-codebase-design)。两者一起构成其他一切之下的词汇层：这个管*领域*，那个管模块的*形状*。它也可以直接调用，当你想要这套纪律、却不想走完本来会加载它的技能的全部步骤时。当你不确定哪个技能合适时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。
