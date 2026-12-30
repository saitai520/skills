## What it does

`grill-me` 拿一个**松散的想法**，对你进行访谈，直到你能对它作出承诺。你不需要一份成形的计划才能开始，因为这次[会话](https://www.aihero.dev/ai-coding-dictionary/session)的目的就是产出一份。它按**轮（round）**提问。每轮覆盖整个**边界（frontier）**，即所有前置条件你已回答清楚的问题。所以它绝不会问你一个依赖尚未听到的答案的问题。

它是**[无状态（stateless）](https://www.aihero.dev/ai-coding-dictionary/stateless)**的。它不写任何文件，不留任何工作区。唯一的结果是你脑中一个更清晰的想法。

## When to reach for it

你通过输入 `/grill-me` 来调用它；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自行调用。请在**全新对话**中启动它，而不是叠在一个你已经让 agent 写好的计划之上。

只要你有一个值得认真对待的想法（一个功能、一个产品方向、一个业务决策、一篇文字），就尽早用它，远在你弄清它涉及什么之前。模糊不是等待的理由，因为这次会话就是为了消除模糊。如果你已经能把这件事描述得很精确，那就不需要 grilling 了。

三个 grilling 技能选哪个，取决于你面前是什么：

- **任何东西，任何地方。** 用 `grill-me`。它不需要仓库，不写文件，主题也不必是代码。
- **有一个代码库需要对齐。** 用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)。同样的访谈，但是[有状态（stateful）](https://www.aihero.dev/ai-coding-dictionary/stateful)的：它读你的代码，把学到的东西记进 `GLOSSARY.md` 和 ADR。
- **大到一次会话装不下。** 用 [wayfinder](https://aihero.dev/skills-wayfinder)。它把整件事画成一张地图，并在其中运行 grilling 会话。

不要开 [plan mode](https://www.aihero.dev/ai-coding-dictionary/agent-mode)。[Plan mode](https://www.aihero.dev/plan-mode-introduction) 会让 agent 匆忙产出一份计划，而你想要它继续提问。

## It's a conversation, not an interview

技能负责提问，但**你**掌握范围。人们经常忽略这一点。这是一次把想法变成决策的会话，和一次产出自信废话的会话之间的区别。

失败模式是**被动**：连续四十个问题都回答"同意、同意、同意"，最后带着一份 agent 写的、你点过头的计划离开。它感觉很有成效，因为耗了很长时间。但你什么都没决定，而结果看起来比实际更确定。

主动意味着掌舵。对细节不够的问题要推回去。发现范围漂移要说出来。说"我不知道"时要当真。这个技能帮助一位工程师，而不是替代一位工程师。结果的质量取决于你回答的质量，而不是问题的数量。

反过来的错误也存在，但更少见：在访谈里待得太久，迟迟不去碰代码。

## Grillable and ungrillable

有些问题靠谈可以回答。有些不能，再多的 grilling 也到不了那里。

"一个长表单还是三个页面？"以及"这个交互应该是什么感觉？"是**不可 grilling 的**。你需要一个可以参照的东西才能回答。碰到这种问题就停下 grilling，用 [prototype](https://aihero.dev/skills-prototype) 构建一个用完即弃的版本，看一眼，然后回来一句话作答。

当你试图靠谈话解决一个不可 grilling 的问题时，会话就会越拖越长。agent 不停地换说法，你不停地猜，范围随不确定性一起膨胀。

## It's working if

- 你反驳了某些东西。一次没有任何你推回的会话，是一次你并不需要的会话。
- 问题分几轮到达，而不是长时间一次一个，且后面几轮明显建立在你前面说过的话上。
- 你到达了一个没预料到的地方，因为某个问题让你看见了一个你一直在无意识中作出的决策。
- 结束时，你能向一个不在场的人为每个选择辩护。

## Common questions

**我应该预期多少个问题，怎么知道它结束了？**

数轮，不数问题。四轮共四十六个问题是一次普通的会话。边界清空时它就结束：每条分支都已访问过，没有留下任何未言明的假设。

**它问了我两百个问题。哪里出了问题？**

通常范围太大。先让 agent 把工作拆小，再逐个 grilling。过长的会话还会漂进**[dumb zone](https://www.aihero.dev/ai-coding-dictionary/smart-zone)**：[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)被填得太满，问题质量随之下降。

**能回到一次只问一个问题的模式吗？**

可以。把这句加进你的全局 `CLAUDE.md`：

```
When grilling, ask one question at a time.
```

**如果我确实不知道答案怎么办？**

直说。"我不知道"是一个真实的回答，一个你答不上来的问题通常意味着该去 prototype，而不是猜。

**写 spec 之前要开新会话吗？**

不用。这次会话的价值正是你刚建立的[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。把同一个对话直接交给 [to-spec](https://aihero.dev/skills-to-spec)。

**模型重要吗？**

比多数技能更重要。Grilling 依赖 [model](https://www.aihero.dev/ai-coding-dictionary/model) 自身关于系统如何崩溃的知识，所以用你最好的模型。实现主要跟随上下文，那里用便宜的模型没问题。

## Where it fits

`grill-me` 是一个**随处可跑、什么都能跑的独立工具**。因为无状态，所以可移植。它不需要仓库、工作区或任何配置，也不假设想法与软件有关。人们用它做业务决策、写作，以及决定下一步做什么：一切他们无法独自想清楚的事。

可移植是与 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 的唯一区别。后者运行同样的访谈，但读取一个代码库来对齐，并把学到的东西记录为 `GLOSSARY.md` 和 ADR。两者底层都用 [grilling](https://aihero.dev/skills-grilling) 技能。`grill-me` 是 user-invoked 的入口，不保存任何状态。

如果你 grilling 的东西确实是软件，你可以把同一个对话交给 [to-spec](https://aihero.dev/skills-to-spec)，继续进入构建流程（这是一个选项，不是这个技能的目的）。当你不确定哪个流程合适，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。
