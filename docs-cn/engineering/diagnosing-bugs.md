## What it does

`diagnosing-bugs` 对一个棘手的 bug 或性能退化运行一个六阶段诊断：构建复现、最小化、给假设排序、埋点、带着回归测试修复、清理。

在存在一个 **tight** 的反馈回路之前，它不允许 agent 形成任何理论：一条有名字的命令，已经跑过一次，在 *这个* bug 上变红，在修复后变绿。拿到一份 bug 报告时，编码 agent 默认的行为是读代码然后猜。这个技能阻止这一点。如果不存在任何能变红的命令，就不存在 Phase 2。这一道闸门就是这个技能存在的意义。回路一旦建立，之后的一切（二分、假设检验、埋点）都是机械操作。

## When to reach for it

输入 `/diagnosing-bugs`，或者当任务合适时 agent 会自行使用它。它是 model-invoked 的，在"diagnose"或"debug this"时触发，或在有人报告东西坏了、抛错、失败或变慢时触发。

在难啃的情况上用它：一眼看不出解法的 bug、间歇性的 flake、两个已知良好状态之间引入的退化。它刻意做到慢而彻底，所以对于一个你想在一条消息里就得到答案的问题，它是错误的工具。

| 你的情境 | 该去哪 |
| --- | --- |
| 一个可以描述为症状的具体缺陷 | 本技能 |
| 一个变慢的 endpoint 或有明确前后对比的时序退化 | 本技能。它有一条性能分支（先测基线，再二分） |
| "这个代码库的瓶颈在哪里？"，没有具体症状 | 不是本技能。它诊断一个已知的故障，不做审计 |
| 别人提交的一份原始 bug 报告，尚未确认或成文 | 先走 [triage](https://aihero.dev/skills-triage) |
| 一次性代码，用来回答设计问题，而不是追查缺陷 | [prototype](https://aihero.dev/skills-prototype) |
| 以测试先行的方式构建一个计划中的行为 | [tdd](https://aihero.dev/skills-tdd) |
| bug 修复之后，问怎样才能从一开始就预防它 | [retro](https://aihero.dev/skills-retro)，在同一个 session 里运行 |
| 不存在能锁死这个 bug 的好 seam | [improve-codebase-architecture](https://aihero.dev/skills-improve-codebase-architecture)，由你自己启动 |

## The tight loop is the skill

Phase 1 得到的投入最多，因为它是唯一困难的阶段。技能列出了构建回路的办法，大致按优先顺序：

1. 在任何能触达 bug 的 seam 处写一个失败的测试。
2. 对运行中的 dev server 发一个 curl 或 HTTP 脚本。
3. 一条带 fixture 输入的 CLI 调用，与已知良好的快照做 diff。
4. 一个 headless browser 脚本，断言 DOM、console 或网络行为。
5. 一次回放捕获：一份保存下来的 request、payload 或事件日志，在隔离环境中跑过这条代码路径。
6. 一个一次性 harness：系统的最小子集，一次函数调用。
7. 一条 property 或 fuzz 循环，用于"有时输出不对"。
8. 一个可以交给 `git bisect run` 的二分 harness。
9. 一条差分循环：同样的输入，旧版本对新版本。
10. 一个 [human-in-the-loop](https://www.aihero.dev/ai-coding-dictionary/human-in-the-loop) bash 脚本，最后手段。技能为此提供了 `scripts/hitl-loop.template.sh`：agent 运行脚本，你在终端里按提示操作，你的回答以可解析的输出返回。

存在 *一条* 回路不是目标。**Tight** 才是：快（秒级）、确定（每次运行同一个结论）、尖锐（断言你的确切症状，而不是"没有崩溃"）、并且 agent 不需要你就能运行。一条 30 秒且 flaky 的回路几乎等于没有。对于一个只在某些时候出现的 bug，目标不是一个干净的复现，而是一个 **更高的复现率**：循环触发条件、并行化、加压、注入 sleep，直到 flake 率高到可以对着它调试。

当 agent 无法构建回路时，技能指示它停下并如实说明，列出它试过的办法，然后向你要 [environment](https://www.aihero.dev/ai-coding-dictionary/environment) 访问权、一份捕获的工件，或者添加临时埋点的许可。它绝不能不管不顾地继续形成假设。

## The gates between phases

这些阶段是闸门，不是清单。在特定条件为真之前，agent 不能进入下一个阶段。

| 闸门 | 必须为真的条件 |
| --- | --- |
| 进入 Phase 2 | 一条有名字的命令，已经运行并连同输出一起粘贴过，能在这个 bug 上变红 |
| 进入 Phase 3 | 复现已复现 *且* 已最小化：剩余的每一个元素都是复现这个 bug 所必需的 |
| 进入 Phase 4 | 存在 3 到 5 条排过序、可证伪的假设，各自陈述其预测，在任何一条被检验之前先展示给你 |
| 进入 Phase 5 | 探针各自对应一条具体预测，一次只动一个变量，每条 debug 日志都带 `[DEBUG-a4f2]` 这样的标签，所以一条 grep 就能把它们全部找出来清理 |
| 完成 | 原始复现不再复现，埋点已移除，commit message 点名了最终被证实的那条假设 |

Phase 5 有一个例外。agent 在修复之前先写回归测试，但前提是存在一条 **正确的 seam**：测试在该 seam 处 exercise 的是 bug 在调用点实际发生的模式。当唯一可用的 seam 太浅时，技能指示 agent 如实说明，而不是写一个给出虚假信心的测试。缺失的 seam 本身就是一条发现，agent 记录它而不是掩盖它。

## Common questions

**它在我只想要一个直接答案的快速问题上触发了。**
这是该技能被报告最多的问题。在 GPT-5.6-Sol 上尤其明显，用户报告它在一个对问题的平铺直叙上触发："模型触发了那个相当正式的 diagnosing-bugs 技能。然后它会去构造一个复现场景（往往是搭一个价值有限的 mock 场景），之后才给我回应或建议。这导致回复延迟相当严重。" 四个不同的人在 [issue #578](https://github.com/mattpocock/skills/issues/578) 上报告了同一问题。已认可的修复方案是先从更轻量的方法开始，只有当问题需要时才进入完整诊断，但这一改动尚未发布。这个技能是针对 Claude Code 的调用行为调校的，一个激活阈值更低的 [model](https://www.aihero.dev/ai-coding-dictionary/model) 会过于频繁地触发它。在修复发布之前，变通办法是说明你想要什么（"直接回答这个，不要诊断"），或者在你的 [harness](https://www.aihero.dev/ai-coding-dictionary/harness) 里禁用它的 model invocation。

**我能把它指向一个代码库，问性能问题都在哪吗？**
不能。它诊断的是一个你已经能点名的故障。它的性能分支针对的是有症状的退化（先建立基线测量，再二分，先测量后修复），而不是主动普查。针对主动版本有一个技能被 [提议并关闭](https://github.com/mattpocock/skills/issues/431)；现在没有任何技能做这件事。

**它写修复之前会停下来问我吗？**
不会。只有 Phase 3 有一个人类检查点：排好序的假设清单在任何一条被检验之前展示给你，而如果你不在，agent 会按自己的排序继续。埋点和修复之间没有闸门，所以在你认同它的根因之前，agent 就可能开始写代码。[Issue #124](https://github.com/mattpocock/skills/issues/124) 要求那道闸门，仍然开放。如果你想要它，调用技能时说出来。

**我已经对这个 bug 报告跑过 `/triage` 了。这是同一件事再干一遍吗？**
部分是，而且两个技能都没有明说。正如一位读者所说："Triage 的第 3 步本质上就是 diagnosing-bugs Phase 1 至 2 的一个浅层、有边界的实例，但两个文件都没有提到对方。" Triage 做一次有边界的"这到底是不是 bug，故障面是什么"检查；本技能做彻底版。先跑 triage 并不浪费，因为它的验证往往给了你 Phase 1 的大部分原材料。但要有心理准备：本技能会把那些工作完整重做一遍，而且不会有交叉引用告诉你这一点。

**它粘贴的复现输出会泄漏机密吗？**
有可能会。技能要求 agent 粘贴调用及其输出，并索取 HAR 文件、日志转储、core dump 之类的工件。没有任何指令让 agent 对它们脱敏。[Issue #674](https://github.com/mattpocock/skills/issues/674) 提出的正是这个问题（凭证、token、cookie 和个人数据被复制进聊天、issue 或 PR），并提议一条脱敏护栏。该 issue 开放且未实现。在此之前，把脱敏当作你自己的职责，尤其是在输出流向任何公开场合之前。

**我的安全扫描器把这个技能标记为高风险。**
Snyk 会标记它，这个标记是误报。它是技能集中唯一随指令附带一个可执行 shell 脚本（`hitl-loop.template.sh`）并要求运行它、curl 一个 dev server 的技能。一个附带的 `.sh` 文件、运行它的指令，再加上出站 HTTP，足以触发静态扫描器。脚本本身大约 30 行 `read -r -p` 提示，暂停等待人类输入。扫描器评估的是这个技能 *可能* 做什么，而不是一个已证实的漏洞。

**`/diagnose` 怎么没了？**
v1.0.0 把它改名为 `/diagnosing-bugs`。旧名字不复存在。你任何串联 `/diagnose` 的东西（wrapper 技能、保存的 prompt）都需要更新。

## It's working if

- 在给出任何理论之前，它先向你展示一条命令和它的红色输出。如果理论先到，说明技能没有在运行。
- 它复现的故障是你报告的那一个，而不是途中发现的邻近故障。
- 它在开始猜测之前先收缩复现，并能告诉你为什么还需要剩下的每一部分。
- 在检验任何一条之前，它向你展示一份排好序的 3 到 5 条假设清单，每条都带一个可证伪的预测。
- 它添加的每条 debug 日志都带 `[DEBUG-a4f2]` 这样的标签，并且当它宣布完成时，grep 那个标签结果为空。
- commit 或 PR message 点名了哪条假设是对的。
- 当它无法用测试锁死 bug 时，它如实说明，而不是写一个浅层的测试。

## Where it fits

`diagnosing-bugs` 是一个随时可用的独立技能。你在东西坏掉时启动它，修复及其回归测试落地时它结束。它不保留状态，也不需要事先设置。[ask-matt](https://aihero.dev/skills-ask-matt) 会把"Something's broken"路由到这里。

有两个邻居值得注意。[retro](https://aihero.dev/skills-retro) 在它之后：修复落地后，在同一个 session 里运行它，问怎样才能从一开始就预防这个 bug，趁 session 还比开始时握有更多信息。`diagnosing-bugs` 从不自己调用 `retro`，因为 `retro` 是 user-invoked 的。[triage](https://aihero.dev/skills-triage) 在它之前，用于以他人原始报告形式到达的 bug，并对相同的前两个阶段做一次更浅的版本。
