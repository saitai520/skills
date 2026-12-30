## What it does

`retro` 回顾一次编程 [session](https://www.aihero.dev/ai-coding-dictionary/session)，针对 agent 的**[environment](https://www.aihero.dev/ai-coding-dictionary/environment)**提出改进建议，让下一次运行更顺利。它读取 session 自己的记录（默认是当前这一次，或者你在 session 日志中指定的某一次）。它找出 agent 挣扎过的时刻，给你一份候选修复清单，按严重程度从高到低排列。

它改变的是环境，不是代码。Agent 上线的那个 bug、它花了二十次 [tool call](https://www.aihero.dev/ai-coding-dictionary/tool-call) 才找到的文件、审阅者漏掉的那条规则：`retro` 都不直接修复。它问的是仓库里的什么让这些事得以发生，并提出能在下次阻止它们的检查、指引或规范。它也只提建议。在你选定某个候选之前，什么都不会改变。

## When to reach for it

你输入 `/retro` 来调用它，agent 不会自行使用它。

在一次比应有的难度更高的 session 结束时用它。比如：agent 为找某个东西搜索了太久，犯了一个工具本可以拦住的错误，或者需要一条它拿不到的信息。顺利的 session 没什么可教的，发现来自困难的那些。如果你想对 session 产出的代码下结论，请改用 [code-review](https://aihero.dev/skills-code-review)。

## Where the findings land

每个候选都属于一个类别，类别决定修复放在哪里：

| Session 里出了什么问题 | 用什么修 |
| --- | --- |
| Agent 花了很久才找到一个文件或事实 | 一个来自它已经会读的文件的**导航指引** |
| 它犯了一个工具本可以拦住的错误 | 一条**[自动化检查](https://www.aihero.dev/ai-coding-dictionary/automated-check)**：lint 规则、类型、测试、pre-commit hook、CI job |
| 审阅者漏掉了一个属于判断题的错误 | 给审阅 agent 的 `CODING_STANDARDS.md` 里的规则 |
| `AGENTS.md` 或 `CLAUDE.md` 过大 | 把其中的导向内容移出去，放进规范或检查 |
| 一次 tool call 相对于它的产出太贵 | 精简该工具，或替换它 |
| 某个导向文件里满是改变不了任何事的行 | 删掉这些**no-op** |
| Agent 需要一条它拿不到的信息 | 扩大它的访问面：把 dev server 日志 tee 到文件，给某个服务只读权限 |

核心思想是：规范属于**审阅者**，而不是实现者。实现 agent 的 context 压力最大，因为它要探索、写代码、调试失败。审阅 agent 拿到的只有一个 diff，别的什么都没有。所以新规则应放在有空间应用它的地方，也就是 review。它绝不放进 [AGENTS.md](https://www.aihero.dev/ai-coding-dictionary/agents-md)，因为无论相关与否，AGENTS.md 都会加载进每个 session 的 [context window](https://www.aihero.dev/ai-coding-dictionary/context-window)。

在 `retro` 写下任何规则之前，它会先给违规定性。**机械性**违规（禁用的 API、import 的形态、文件位置规则）配一条确定性检查，因为检查可以失败，而规范文件里的一句话不能。只有真正的判断题（没有任何 linter 能强制执行的）才变成文字。如果仓库没有任何防护（没有 pre-commit hook，也没有运行 lint、typecheck 和测试的 CI job），`retro` 会把这本身作为一条发现报告出来。

## Common questions

**它是自己把 lint 规则写出来，还是等一句"好"？可以把它接到每个 session 之后自动运行吗？**

它等。`retro` 只提建议。在你选定候选之前什么都不变，所以它不亲手编辑任何东西，也不自动安装任何 hook。这是刻意的。一位用户在被"自动 hook 卡住好的修改"坑过之后，正是为此提出了请求。决定什么值得一条永久检查需要判断，所以这个技能保持 [human-in-the-loop](https://www.aihero.dev/ai-coding-dictionary/human-in-the-loop) 且只能由用户调用。确实有用户在每次实现运行后都跑它。但顺利的 session 没什么可教，所以每次 session 后都跑一遍，多半只产出没人需要的规则。没有 dry-run 模式。一条建议的检查和其他代码一样都是代码，所以在让它有权力挡住 merge 之前，先拿仓库试一试。

**它会不会让 lint 规则无限堆积？它会不会建议删掉某条？**

会堆一部分，而这是它最弱的环节。它能删除文字类的东西：导向文件里的 no-op，以及 `AGENTS.md` 或 `CLAUDE.md` 里本应放进规范或检查的导向内容。当这些文件过大时，它会标记它们以供删除。它只对照它读到的那一个 session 来判断，所以把每一条当作删除测试的候选，而不是结论。它不审计自己上个月提出的 lint 规则、hook 或 CI job。它只看到一个 session，所以无法告诉你某条规则现在触发得太频繁，或者它背后的 bug 已经消失。你仍然必须亲手修剪检查。一条在好代码上频繁触发的规则就是该移除它的信号。

**它会不会只是编出泛泛的建议来填满自己的类别？**

这是对它最尖锐的批评。一位用户发现"任务一完成，AI 往往会忘记 session 中段的挣扎，编出泛泛的建议来满足 retro 的各个类别。"每个候选都必须来自 session 自己的记录，这样建议才针对那一次 session。这有代价也有收益。它很少编出不相干的东西，但可能对这一 session 恰好在做的事权重过大。任何无法追溯到具体时刻的候选都请丢弃。严重程度排序也请当作初稿，因为一个安静而昂贵的错误可能排在吵闹而廉价的错误之下。

**我的 session 很长。现在就跑，还是开个新的？**

默认它审阅当前 session。这是最好的情形，因为挣扎还留在 [context window](https://www.aihero.dev/what-is-the-context-window) 里。如果 session 已经移出了 [smart zone](https://www.aihero.dev/ai-coding-dictionary/smart-zone)，先 [clear](https://www.aihero.dev/ai-coding-dictionary/clearing) 它，再让一次新的 `/retro` 在 session 日志中指向之前那个 session。

**Agent 反复犯同一个错误，我该往 `CLAUDE.md` 里加一行吗？**

通常不该，而 `retro` 对这一点比任何事都更反对。`CLAUDE.md` 里的每一行都会加载进每个 session，稀释文件里其他所有内容的权重，并随代码变化而过时。如果错误是机械性的，修复是一条会失败的检查。如果是判断题，它放进审阅者会读的编码规范里。`AGENTS.md` 和 `CLAUDE.md` 是放导航指引的，其他什么都少放。出于同样的原因，`retro` 也不是一个[记忆系统](https://www.aihero.dev/ai-coding-dictionary/memory-system)。它不存储发生过什么。它改变环境，让错误无法再次发生。

**我的配置里提到了 `CODING_STANDARDS.md`，但我没有这个文件。它从哪来？**

没有任何技能附带这个文件。当某个 session 第一次为审阅者发现一条判断题规则时，`retro` 会提议创建它。你接受之后，[code-review](https://aihero.dev/skills-code-review) 会读它。你已有的其他规范文档（比如 `CONTRIBUTING.md`）也以同样的方式运作。

**它和 `improve-codebase-architecture` 有什么不同？**

输入不同。[improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture) 只需要代码，并寻找代码上的结构性改进。`retro` 需要一份 session 历史，它改进的是 agent 工作所处的环境，不是代码。两者你都会用到，谁也替代不了谁。

## It's working if

- 每个候选都能追溯到 session 里的一个具体时刻，而不是一条泛泛的最佳实践。
- 重复出现的错误变成了会失败的检查，而你的 `AGENTS.md` 随时间变短，不是变长。
- 如果某条检查已存在但没接上，发现是"把它接上"，而不是提议新建一个。
- 同类任务的下一次 session 更快地找到它需要的东西。

## Where it fits

`retro` 是主链的最后一步，在这里你回顾整条链的运行情况：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

在一次值得学习的构建之后运行它，可以在同一个 session 里，也可以指向那个 session 的日志。顺利的构建之后可以跳过它。

- [code-review](https://aihero.dev/skills-code-review) 是 `retro` 最常调校的审阅 agent。新的编码规范放在它的 Standards 轴会读的地方。
- [writing-for-agents](https://aihero.dev/skills-writing-for-agents) 为 `retro` 提议的每个导向文件和技能设定写作风格，`retro` 会在开始之前加载它。

当你不确定当前情况需要哪个技能时，[ask-matt](https://aihero.dev/skills-ask-matt) 会在整套技能中为你路由。
