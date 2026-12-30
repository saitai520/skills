## What it does

你在没听懂一条消息时输入 `wait-what`。[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 随后把刚才说的内容重新讲一遍。它会补上你缺失的上下文，用平实的语言，并使用你项目 `GLOSSARY.md` 里的词汇。

这个技能只有三行。这是设计，不是未完成的草稿。反对冗长的技能通常失败，因为它们长得太长。一个四百行的简洁技能仍然让[模型](https://www.aihero.dev/ai-coding-dictionary/model)保持冗长，因为模型模仿的是技能的长度，不是它的要求。这一个只有一个精确的引导词，别的什么都没有。

## When to reach for it

你通过输入 `/wait-what` 来调用它。agent 不会自行调用它，也不应该。只有你知道自己是什么时候跟不上的。

一旦发现自己开始略读，就立刻用它。比如，agent 开始使用它自己发明的行话，一句话塞了五个缩写，或者解释了一个你从没见过其前提的决策。它修复的是你已经身在其中的这场对话。想从源头阻止行话出现，用 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)，它提前建立共享语言。

## The name is the mechanism

引导词是 **wait**。"Be concise" 是对 agent 输出的指令，模型服从它的方式是砍掉字词，让你更加跟不上。**Wait** 关心的是*你的*状态。它表明你在这里停止了理解。听到"be brief"的 agent 写出砍得七零八落的碎片。听到"wait, you lost me"的 agent 会退回去重新解释。

这个区别就是整个技能。每一种流行的反冗长方案点名的都是*输出*：`/tldr`、`/no-fluff`、`/talk-normal`。模型过度矫正成更短却同样不清晰的碎片。点名*倾听者*则同时要来两样东西：更少的字词，**以及**你缺失的上下文。

技能说重新讲**那个（that）**，而不是"那条最后的消息"。让你跟丢的东西通常比一段话更大，所以由 agent 决定往回退多远。

## It plugs into the language you already have

正文复用你的全局 `CLAUDE.md` 和项目 `GLOSSARY.md` 里已有的引导词。ASD-STE100 Simplified Technical English 设定语域。通用语言（ubiquitous language）提供名词。技能、`CLAUDE.md` 和 `GLOSSARY.md` 使用相同的 [token](https://www.aihero.dev/ai-coding-dictionary/token)，所以调用它不是一条新指令。它是对 agent 已经同意过的一条指令的提醒。

如果你没有 `GLOSSARY.md`（也没有 `GLOSSARY-MAP.md` 指向一个适用于当前上下文的文件），技能照常工作。你只是失去领域词汇这一半。

## It's working if

- 重新讲的那一遍**更短也更清楚**，而不是更短也更生硬。
- 它补上了你缺失的前提，而不只是删字。
- 项目的名词取代了自造的名词。你 `GLOSSARY.md` 里的术语回来了。
- 你可以连续用两次，它不会退化成一味求短。

## Where it fits

你可以在任何时点、任何对话、任何其他技能之内使用 `wait-what`。它事后修复一条消息。真正的修复是提前商定的共享语言，那是 [grill-with-docs](https://aihero.dev/skills-grill-with-docs)：一场边走边运行 [domain-modeling](https://aihero.dev/skills-domain-modeling) 的 [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling) 会话，把你们双方使用的词汇记进你的 `GLOSSARY.md`。如果你不确定哪个技能适合当下，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。
