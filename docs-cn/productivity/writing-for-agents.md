## What it does

`writing-for-agents` 是写面向 agent 的文档的参考：一个技能、一份 `AGENTS.md` 或 `CLAUDE.md`、一份 [spec](https://www.aihero.dev/ai-coding-dictionary/spec)、一条运行时提示词、一份 README，任何 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 要读的文档。格式不同，写法不变。同一组杠杆让每一种都变得可预测，于是 agent 在每次运行时遵循同一个*过程*（不一定产出相同的输出）。

它的默认修复是删除，不是解释。让一个 agent 为另一个 agent 写指令，它会花掉大部分字词解释[模型](https://www.aihero.dev/ai-coding-dictionary/model)已经知道的东西。那些句子每一条都是**no-op**：消耗[上下文](https://www.aihero.dev/ai-coding-dictionary/context)却不改变任何行为。这份参考帮你找到它们，所以它对一份你已有的文档和一份空白文件同样有用。

它在 v1.1 之前叫 `writing-great-skills`。新名字贴合它一直以来的样子。其中几乎没有内容是技能专属的。技能专属的机制（frontmatter、model- 与 user-invoked 的选择、router 技能）放在一个链接的 `SKILL-MECHANICS.md` 里，只有当你面前的文档是一个技能时才需要读。

## When to reach for it

输入 `/writing-for-agents`，或者当你在创建或编辑技能、修改 `AGENTS.md` 或 `CLAUDE.md` 时，agent 会自行调用它。

对 agent 要读的其他一切，手动调用它：你的文档、spec 和 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket)，system 和 [AFK](https://www.aihero.dev/ai-coding-dictionary/afk) 提示词。检验只有一个问题：agent 会读这个吗？agent 怎么拿到文档无关紧要：一个指针点名它，一个人粘贴它，或者它在仓库里。要弄清一个代码库包含什么，用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)。这份参考控制的是一份文档读起来如何，不是它知道什么。

## The two loads

核心观念是每份文档和指针都要花费的两笔预算：

- **Context load**：常驻加载的材料对 agent 窗口的成本：一行 `AGENTS.md`、一条技能描述，任何每个[回合](https://www.aihero.dev/ai-coding-dictionary/turn)都占在上下文里的东西，无论它是否被触发。
- **Cognitive load**：你记住哪些文档存在、何时调用每一个的成本。你就是索引。不要试图把这笔成本最小化，因为它是人类能动性的代价。

一旦用这两笔负担思考，大多数写作决策（拆或不拆、内联还是披露、指向还是推送）就成了在不同地方做出来的同一个权衡。

## The levers

- **[Context pointers](https://www.aihero.dev/ai-coding-dictionary/context-pointer)**：常驻上下文的引用，点名不在上下文里的材料，并编码何时取用。一条技能描述和一行点名某文档的 `AGENTS.md` 是同一个东西。决定 agent 多可靠地遵循指针的是它的*措辞*，不是它的目标。
- **Information hierarchy**：从文件内步骤，到文件内参考，再到指针后面的披露式参考的阶梯。**[Progressive disclosure](https://www.aihero.dev/ai-coding-dictionary/progressive-disclosure)** 是把材料沿阶梯下移，让顶部保持易读。
- **Completion criteria**：每一步的完成条件有多清晰、多严格，以及这种严格引发的**legwork**。它们是对**过早完成（premature completion）**的防御。
- **Leading words**：模型预训练里已有的紧凑概念（*tight*、*red*、*[tracer bullet](https://www.aihero.dev/tracer-bullets)*），agent 在运行文档时用它思考。它在两个位置起作用。在正文里它引导执行，在指针里它触发调用。
- **Pruning**：单一事实来源、相关性，以及逐句应用的 no-op 检验，针对的是**重复（duplication）**、**沉积（sediment）**和**蔓延（sprawl）**。

## Common questions

**`/writing-great-skills` 去哪了？**
就是这个技能，v1.1 改的名。早在改名之前，用户就把它用在 `AGENTS.md`、文档、spec、ticket 和运行时提示词上了。结构、引导词和剪枝适用于任何 agent 要读的文本。没有别名。用新名字重新安装。

**"Writing for agents"：所以是 agent 来写？**
恰恰相反。你是作者；agent 是读者。这正是它难的地方。你为一个已经读过一切的读者写作，所以解释是浪费，精确是全部工作。

**难道我不能直接让 agent 替我写？**
可以，而且它会产出一份冗长的东西。放任不管，模型会解释它已经知道的东西，它也不会自己做 no-op 检验或主动寻找引导词。用这份参考来审阅草稿。它的大部分价值来自那一遍审阅。

**我让一个 agent 精简一份文档，它把功能剪掉了。**
被要求"streamline"的 agent 以长度为目标优化，因为长度是它们唯一看得见的东西。no-op 检验检查的是行为，不是风格：删掉那一句，看 agent 的行为有没有变。当一个句子不合格时，删掉整个句子，而不是从中修剪字词；有分歧时靠运行文档来裁决，不要靠争论。

**我怎么知道什么时候算完成？**
当它起作用，并且你再也找不到重复、沉积或 no-op 的时候。没有自动化 eval。你靠手动运行文档并用失败模式词汇来诊断问题来检验。当一份文档行为不当时，同样的词汇帮你修它：先说出失败模式的名字，再修它。

**这个东西该放进 `CLAUDE.md` 还是别的地方？**
问你想付哪笔账。`CLAUDE.md` 无条件加载进每个[会话](https://www.aihero.dev/ai-coding-dictionary/session)。指针后面的材料在触发之前只花指针自己那一行。十次会话里只适用一次的东西，会在其余九次里白白支付 context load。

**每个新模型出来我都要重写我的文档吗？**
多数情况下不用，而且针对单一模型过度调优会带来自己的问题。为一个新模型做的更新，通常只是再做一轮 no-op 清理，而不是重写。

**我的技能只对我构建它的那个任务有效。**
常见方法（亲自做一遍工作，然后让 agent 把它写成技能）贴合那一次运行贴得太紧，例子出来得太具体。把那一次运行留作证据，然后有目的地泛化：剥掉只属于那个仓库和那些文件的东西，为这一类任务而写。

**英语不是我的母语。我会失去引导词的优势吗？**
不会。找出用最少 [token](https://www.aihero.dev/ai-coding-dictionary/token) 装下最多行为的那个词，是这份参考替你做的工作。

## It's working if

- 文档越改越好时越改越短，而且你会惊讶剩下的这么少。
- 你能指着一个引导词，看到它在不止一处改变 agent 的行为。
- 没有任何东西以任何形式被说了两遍。重复是一份文档从未被测试过的最可靠标志。
- 只有一个分支需要的参考，放在指针后面，而不是主文件里。

## Where it fits

这是一份随时可用的独立参考。它适用于整套技能，不适用于某一个。这里的每个技能都是用它写成的，它也覆盖其他技能产出的文档（一份 `GLOSSARY.md` 和它的 ADR、一份 spec、一张 ticket），一旦 agent 必须读它们。它唯一直接的调用方是 [retro](https://aihero.dev/skills-retro)，后者在提出任何 steering 文件或技能之前先加载它。当你不确定哪个技能或流程适合一个任务，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你在整套技能里路由。
