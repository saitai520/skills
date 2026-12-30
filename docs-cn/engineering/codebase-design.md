## What it does

`codebase-design` 修正你设计模块时使用的词汇：**module**（模块）、**interface**（接口）、**depth**（深度）、**seam**（缝）、**adapter**（适配器）、**leverage**（杠杆）、**locality**（局部性）。它精确定义每一个词，禁用那些含混的替代品（"component"、"service"、"API"、"boundary"），并陈述由这些定义推出的少数几条原则。

它是一份参考，不是一个流程。它不跑循环，不产出工件，也从不停下来问你问题。其他每个涉及设计的技能都使用它的词汇。它单独使用时，只给你这些词，然后停止。调用前先知道这一点。如果你把一个 [session](https://www.aihero.dev/ai-coding-dictionary/session) 指向一个既没有流程也没有停止规则的技能并说"go"，agent 会自己发明一个流程。下面的常见问题展示了那会是什么样子。

## When to reach for it

输入 `/codebase-design`，或者当设计任务合适时 agent 会自动使用它。

当你已经知道要重新设计哪段代码、需要思考它的形态时用它：seam 放在哪里、interface 能缩到多小、一次抽取是否能从调用方那里移走复杂度。也用它来平息一场关于某个设计词汇含义的争论。

有几个技能与它相近。按你手头的问题选择：

| 问题 | 技能 |
|---|---|
| 单个模块的形态：它的 interface、seam、depth | `codebase-design` |
| *领域词汇* 的问题："account" 有三种含义，两个人对 "cancellation" 理解不同 | [domain-modeling](https://aihero.dev/skills-domain-modeling) |
| 你还不知道 *哪个* 模块要重新设计 | [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture)（找出候选者的普查） |
| 你想让设计被质疑，而不只是被命名 | [grilling](https://aihero.dev/skills-grilling) |
| 有一个具体行为要构建，并且你想要经得起重构的测试 | [tdd](https://aihero.dev/skills-tdd) |

## The vocabulary

词汇表就是这个技能。技能把每个术语对照其他术语来定义，并给出每个术语所取代的旧词。

| 术语 | 含义 | 不要说 |
|---|---|---|
| **Module** | 任何有 interface 和实现的东西。刻意做到规模无关：一个函数、一个类、一个包、一个跨层的切片。 | unit、component、service |
| **Interface** | 调用方正确使用它所必须知道的一切：类型签名，外加不变量、顺序约束、错误模式、必需配置、性能特征。 | API、signature |
| **Depth** | interface 上的杠杆：调用方或测试每学会一单位 interface 能 exercised 多少行为。**Deep**：小 interface 背后藏着大量行为。**Shallow**：interface 几乎和实现一样复杂。 | 无 |
| **Seam** | Michael Feathers 的术语：一个可以在不编辑该处的情况下改变行为的地点。它是 interface 的 *位置*，把它放在哪里本身就是一个独立决策，与 seam 背后放什么无关。 | boundary |
| **Adapter** | 在某个 seam 处满足某个 interface 的具体事物。它命名的是一个角色，不是一类东西：一个内存 fake 和一个 Postgres repo 都是 adapter。 | 无 |
| **Leverage** | 调用方从 depth 得到的东西：每学会一单位 interface 获得更多能力。 | 无 |
| **Locality** | 维护者从 depth 得到的东西：改动、bug 和验证都留在同一处，所以一次修复覆盖所有调用方。 | 无 |

这个技能 *不* 把 depth 定义为实现行数与 interface 行数之比，那是 Ousterhout 自己的定义。那个指标会奖励填充实现行数，所以技能改用 depth-as-leverage（深度即杠杆）。

## The four principles

- **Depth 是 interface 的属性，不是实现的属性。** 一个 deep 模块内部可以由小的可替换部件构成。调用方根本看不到它们。模块可以有自己测试使用的内部 seam，以及 interface 处的一个外部 seam。
- **删除测试（the deletion test）。** 想象删掉这个模块。如果复杂度随之消失，它就是一个透传层。如果复杂度在 N 个调用方处重新出现，它隐藏的就是真实复杂度。
- **Interface 就是测试面。** 调用方和测试跨的是同一条 seam。如果你想测试 interface *背后* 的东西，说明这个模块的形状不对。
- **一个 adapter 意味着一条假设性的 seam。两个 adapter 才意味着一条真实的 seam。** 在有东西跨 seam 变化之前，不要切 seam。只有单一 adapter 的 seam 只是间接层。

两个配套文件走得更深，技能按需读取而不是预先读取。[DEEPENING.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/DEEPENING.md) 把候选者的依赖分为四类（in-process、local-substitutable、remote-but-owned、true-external），因为类别决定了你如何跨 seam 测试深化后的模块。[DESIGN-IT-TWICE.md](https://github.com/mattpocock/skills/blob/main/skills/engineering/codebase-design/DESIGN-IT-TWICE.md) 启动并行的 [sub-agents](https://www.aihero.dev/ai-coding-dictionary/subagent)，为同一个模块产出三个或更多截然不同的 interface，然后在 depth、locality 和 seam 位置上比较它们。

## Common questions

**在 TypeScript 里我到底该怎么构建一个 deep module？**

这是关于该技能被问得最多的问题，而技能并不回答它。它定义了 deep module *是* 什么；对如何阻止一个越界的 import 绕过 interface，它只字未提。[Issue #458](https://github.com/mattpocock/skills/issues/458) 说得很直白："假设我们对 interface 满意，它隐藏了细节，等等。但我们怎么强制执行这一点？我认为如果没有 linting 或清晰的护栏，人类和 LLM 都会随着时间把它弄乱。" 那个线程里给出的答案有三个选项：用 class 或 IIFE 包起来并接受 class 会变得巨大；把它做成 monorepo 里的一个 package 并接受 monorepo 工具；或者用 [dependency-cruiser](https://github.com/sverweij/dependency-cruiser) 这样的 linter 禁止绕过 interface 的 import。在这些机制里，Effect 最好，dependency-cruiser 第二。仓库的 `in-progress/` bucket 里有一个 `setup-ts-deep-modules` 技能，它建立了 `src/packages/<name>/index.ts` 约定，但那是没有文档页的 beta 频道技能，而且不带 lint 规则。

**我把一个 session 指向它，结果它花了 100k [tokens](https://www.aihero.dev/ai-coding-dictionary/token) 重新设计我从没问过的东西。**

这是一个已知问题，记录为 [issue #449](https://github.com/mattpocock/skills/issues/449)。这个技能是 model-invoked 的，并把自己描述为词汇表，但其中没有任何东西硬性阻止 agent 把它当成一个可运行的流程。当被指示"在 /codebase-design 里继续并推进未决问题"时，一个 agent 挑中了技能中最像流程的部分：`DESIGN-IT-TWICE.md` 里的并行 sub-agent。它重新探索了上一个 session 已经摸清的代码，长时间工作之后才开始提问。这个技能没有任何驱动型技能具备的护栏（检查点、一次只问一个问题、不自动推进），因为它是一份参考。变通办法是调用一个驱动型技能（`/grill-with-docs`、`/improve-codebase-architecture` 或 `/tdd`），并把 `codebase-design` 当作它的词汇表使用。该 issue 仍然开放。

**`design-an-interface` 去哪了？还有，有 `/interface-design` 这个技能吗？**

这个技能取代了 `design-an-interface` 并继承了它的内容。没有任何东西缺失。它的"design it twice"技法（并行 sub-agent 生成截然不同的设计，源自 Ousterhout）作为 `DESIGN-IT-TWICE.md` 随本技能发布。另外，不少人要求一个专门的 `/interface-design` 技能来承载 deep-module / thin-interface 理念；这个技能已经覆盖了该理念，也没有单独技能的计划。如果你是冲着这两个名字来的，这一页就是你要找的。

**这不就是一个文件结构约定吗，比如文件夹、barrel file、feature slice？**

不是。很多人就此表达过反对，技能没有改变。[Issue #95](https://github.com/mattpocock/skills/issues/95) 提议把一种形式化的分形树文件结构作为 [deep modules](https://www.aihero.dev/how-to-make-codebases-ai-agents-love) 的具体实现；回复是两者相互独立："deep modules 关乎 interface 的设计和通过严格 interface 访问，与文件系统长什么样无关。你完全可以在这个方法下拥有 shallow modules。" #458 里出现了同样的争论："我觉得你可能把 module 概念和文件系统绑得太紧了。文件系统当然可以作为 module 形状的有用提示，但构建 deep modules 并不需要动用文件系统。" 词汇表刻意把 **module** 定义为规模无关，正是为此。

**`tdd` 真的使用这套词汇吗？**

现在是了，但很长一段时间里没有。v1.0 把 `tdd` 里的内联 deep-module 注释移除，换成这个共享技能，但没有人加回指路指针，于是 `tdd` 自己定义了 "seam" 而不引用任何东西。指针现在已经在 `tdd` 里，当未决问题是 interface 的形状而非测试时，agent 会跟随它。`tdd` 仍然拥有"你在哪里 *测试* 的那条 seam"这个含义；这个技能拥有 seam 背后的模块形状。

**design-it-twice 模式在 Claude Code 之外能用吗？**

不能顺利地用。`DESIGN-IT-TWICE.md` 写着"使用 Agent tool 并行生成 3 个以上 sub-agent"，而 "Agent" 是 Claude Code 的一个 [tool](https://www.aihero.dev/ai-coding-dictionary/tool) 的名字。这个仓库为其他 [harness](https://www.aihero.dev/ai-coding-dictionary/harness)（包括 Codex）提供了元数据，那些 harness 可能没有叫这个名字的 tool。所以并行设计阶段的可移植性低于技能元数据的暗示。[Issue #564](https://github.com/mattpocock/skills/issues/564) 在追踪此事，仍然开放。

**我可以往词汇表里加自己的概念吗，比如 connascence、module secrets、[progressive disclosure](https://www.aihero.dev/ai-coding-dictionary/progressive-disclosure)？**

有人提议过。[Issue #180](https://github.com/mattpocock/skills/issues/180) 把 Parnas 的 module secrets 和 Page-Jones 的 connascence 作为命名层加进来，用于命名 *什么* 在跨 seam 泄漏，并附了可用的 diff；[issue #303](https://github.com/mattpocock/skills/issues/303) 提议在实现内部做 progressive disclosure，让一个在公共 interface 处 deep 的模块内部也有结构。两者都开放且未合并。已发布的词汇表刻意保持很小，技能自己给出了原因：一致的语言是全部意义所在，一个没人能一致使用的术语比没有术语更糟。

## It's working if

- 设计对话不再产出 "component"、"service" 和 "boundary" 这些词，开始产出 "module"、"interface" 和 "seam"。
- 有人能对一个提议的抽取说出它是否通过删除测试，而不用含糊其辞。
- 一条提议的 seam 附带第二个 adapter 的名字，而不只是第一个。
- 关于某个 interface 的讨论覆盖不变量、顺序和错误模式，而不只是类型签名。
- 调用它不会启动一个 session。如果 agent 仅凭 `/codebase-design` 就开始读文件、提重构，那它把这份参考误认成了驱动流程。

## Where it fits

`codebase-design` 是一个 **随时可用的独立技能（reach-for-it-anytime standalone）**，是工程技能底下的词汇层，而不是任何链条中的一步。它最近的邻居是 [domain-modeling](https://aihero.dev/skills-domain-modeling)，那是针对 *问题领域* 词汇而非模块形态的平行参考。两者通常一起用，因为给一个 deep module 命名得当需要两者。[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 是另一个：它普查代码库寻找深化候选，并用这份词汇表书写每一个候选，所以它负责找到模块，而你在本技能的词汇中设计它。当你不确定哪个技能或流程合适时，[ask-matt](https://aihero.dev/skills-ask-matt) 为你路由。
