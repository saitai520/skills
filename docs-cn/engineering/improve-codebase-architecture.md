## What it does

`improve-codebase-architecture` 对代码库做一次调研，寻找**加深机会（deepening opportunity）**。这些是浅模块（接口几乎和它隐藏的东西一样复杂）可以变成深模块的地方。它把它们写成一份自包含的 HTML 报告，然后对你选中的那一个发起 [grilling](https://www.aihero.dev/ai-coding-dictionary/grilling)。

它从不修改代码。整场运行只产出一段对话和你操作系统临时目录里的一个 HTML 文件。重构由你稍后在一个单独的[会话](https://www.aihero.dev/ai-coding-dictionary/session)里、通过正常的构建流程完成。这让它是一次调研，而不是重构工具，所以你可以在一个还没准备好去动的代码库上运行它。

两道过滤防止报告变成泛泛的清理建议。第一，每个候选必须通过**删除测试（deletion test）**：如果移除这个模块，它的复杂度是会移到一个更小的接口后面，还是扩散到所有调用者？只有第一种情况得到一张卡片。第二，除非你把它指向特定区域，它会先读最近的 commit 历史，把扫描聚焦在经常变更的路径上。在没人碰的代码里的加深，是一次永远收不回成本的重构。

## When to reach for it

由你输入 `/improve-codebase-architecture` 来调用；[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 不会自己主动使用它。

它不是主构建循环里的一个步骤。你周期性地运行它，为改善代码库的工作排入队列。人们在四种情况下使用它：

| 情况 | 怎么用 |
| --- | --- |
| 日常维护 | 每隔几天、或有空的时候跑一次，让结构不至于在 feature 之间腐化。 |
| 大型构建之前 | 把它指向 [spec](https://www.aihero.dev/ai-coding-dictionary/spec)，问 "how can we make this change easy?" 这是对它最有效的 prompt。 |
| Brownfield 审计 | 在一个庞大的、无结构的或 [vibe-coded](https://www.aihero.dev/ai-coding-dictionary/vibe-coding) 的仓库上跑一次，摸清它的形状。 |
| 遗留测试工作 | 在你对着不可测试的代码写测试之前，用它找出缺失的接缝。 |

它与兄弟技能容易混淆之处：

- 要设计一个你已经选定的模块，用 [codebase-design](https://aihero.dev/skills-codebase-design)。这个技能找出要处理的模块，`codebase-design` 是你设计它的地方。
- 对于大到一个会话装不下的整项工作，用 [wayfinder](https://aihero.dev/skills-wayfinder)。
- 对于"这个具体的东西坏了"，用 [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs)。当真正的发现是没有好的接缝来锁住这个 bug 时，它会把你送回这里。

## Prerequisites

运行它不需要任何前置条件。如果 `GLOSSARY.md` 或 `docs/adr/` 里的 ADR 存在，它会读它们并使用你领域自己的名词。候选读起来就会是 "deepen the Order intake module"，而不是 "refactor the FooBarHandler"。

它写入两个位置。报告写到 `<tmpdir>/architecture-review-<timestamp>.html`，在仓库之外。在 grilling 循环期间，它会在 `GLOSSARY.md` 里添加或打磨术语，并在文件不存在时创建它。它还会提议把一个被否决的候选记录为一份 ADR，让未来的运行不再提出它。

## Depth, and the report that hunts for it

这个技能建立在一个概念上：**深度（depth）**。深模块把大量行为藏在一个小而稳定的接口后面。浅模块通过一个几乎和底下代码一样宽的接口暴露它的实现。报告寻找三种形式的浅：

- 只为了可测试性而抽出的纯函数，而真正的 bug 在调用者如何使用它们（没有**局部性（locality）**）。
- 跨越自身**接缝（seam）**泄漏的模块。
- 不打开五个文件就无法理解的概念。

对每一个，它提出修复它的加深方案。

每个候选是一张卡片，包含涉及的文件、摩擦点、一个平实的英文解决方案、以**局部性**和**杠杆（leverage）**衡量的收益、一张前后对比图，以及一个强度徽章。

| 徽章 | 对你意味着什么 |
| --- | --- |
| `Strong` | 删除测试清晰地通过，摩擦是真实的。认真对待这些。 |
| `Worth exploring` | 加深方案说得通，但收益取决于代码接下来往哪走。 |
| `Speculative` | 为完整性而收录。大多数可以忽略。 |

报告以一条 **Top recommendation** 结束：它会最先做的那一个候选。然后技能停下来，问你想探索哪个候选。那一刻你什么都没决定，也没有任何代码被改动。

## What happens after you pick one

当你选中一个候选，一场 [grilling](https://aihero.dev/skills-grilling) 会话就在它上面展开。它覆盖约束、什么藏在接缝后面、哪些测试能活下来、加深后的接口应该长什么样。那场会话的产出是一个决策，不是一个 diff。从那里开始走正常流程：把决策带进 [to-spec](https://aihero.dev/skills-to-spec)，然后 [to-tickets](https://aihero.dev/skills-to-tickets)，然后 [implement](https://aihero.dev/skills-implement)。

## Common questions

**它就一个想法盘问了我一个小时，而不是给我看选项。我能关掉吗？**

可以。调用时说出来（"don't grill me, just show the report"）。这是关于这个技能最常见的抱怨。一位用户起初把它当作"a convenient way to get a thorough analysis of improvements"，但 grilling 循环加入之后，觉得它"borderline unusable"。在他的会话里，它提出单一方案，然后问 "10's or 100's of questions"。设计意图是报告先行，grilling 只在你选中的候选上开始。但较弱的[模型](https://www.aihero.dev/ai-coding-dictionary/model)会直接跳到对自己第一个想法的访谈。那个讨论串里的结果因模型而异很大。这是一个 open issue，技能还没有文档化的 no-grill 模式。

**报告打开时是没有样式的原始 HTML，图也没有。发生了什么？**

报告从 CDN 加载 Tailwind 和 Mermaid，所以打开它需要网络访问。如果有什么拦住了这些脚本，页面会在没有任何报错的情况下坏掉。在被报告的案例里，一个安全钩子要求 SRI hash。agent 加上了，但 CDN 给浏览器返回的字节和给计算出 hash 的 `curl` 不同，于是浏览器拦掉了脚本。离线和锁死的环境有同样的问题。agent 看不到它，因为它从不渲染页面。变通办法是要求内联 CSS 和手绘 SVG 图，而不是 CDN 配置。这是一个 open issue。

**它给了我十二个候选。我在同一个会话里逐个处理，还是开新会话？**

一个会话一个候选。如果你在一段对话里处理好几个，[上下文窗口](https://www.aihero.dev/ai-coding-dictionary/context-window)会同时被报告、grilling、领域模型编辑和代码变更填满。报告只是一个临时文件，所以带走的是候选，不是文件。选一个，grill 它，把决策带进 `/to-spec`。把其余的变成以后可以单独拾起的 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket)。把选中的改进放进一份 spec，而不是直接进实现。人们常问这个问题，而技能本身没有为它文档化任何工作流。

**我该怎么 prompt 它？**

用你接下来要构建的东西来 prompt 它。如果一场大构建要来了，把它指向 spec 并问 "how can we make this change easy?" 没有 prompt 的运行会自己找热点。这对日常维护足够了，但一个方向能让报告变得可行动。

**它对大型遗留代码库有效吗？**

部分有效。它对缺少一致结构的大型现有代码库效果很好，而且是任何一次性结构搭建之后的推荐维护工具。但项目已经失控的用户报告它 "helped a little but still doesn't seem to cut it"。一位拥有八年遗留代码库的开发者报告模型原地打转，尽管同一个技能在整洁的仓库上能产出干净的图。这种情况还没有专门的 `/refactor` 技能。如果代码库没有共享词汇，先运行 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 来建立一套。这通常能让这个技能的产出好得多。

**它和 `/codebase-design` 有什么不同？**

`/codebase-design` 是一份参考，不是会话驱动器。它提供词汇（module、interface、depth、seam、adapter、leverage、locality），这个技能使用这些词汇。如果你把 `/codebase-design` 当任务交给一个全新的 agent，它会以一种已知的方式失败。它没有自己的流程可循，于是 agent 自己发明一个流程，重新探索代码，跑了非常长时间才开始问你任何问题。运行这个技能，让它使用那个。

**它会不会有一天告诉我代码库没问题？**

很少，所以开始之前心里有数。这个技能的存在意义是输出发现，所以它倾向于产出候选，而不是得出没问题的结论。用强度徽章来校正这一点。如果一份报告里的每个候选都是 `Speculative`，那就是技能什么都没找到。

**它在 Codex 或其他 harness 里能工作吗？**

部分能。探索步骤直接点名 Claude Code 的 `Agent` 工具加 `subagent_type=Explore`。没有那个工具的 [harness](https://www.aihero.dev/ai-coding-dictionary/harness) 可能跳过并行探索，而不是用它自己的等价物。技能仍然会跑，但扫描没那么彻底。有人提议过一次 harness 中立的重写，但尚未合并。

**我该怎么在 TypeScript 里真正实现深模块？**

这个技能没有提供好的答案。人们常想要一份 `TYPESCRIPT.md`，为这些原则给出具体的文件和模块布局，但它不存在。技能告诉你加深属于哪里、什么藏在接缝后面。把那个变成包或目录结构是你自己的事。

## It's working if

- 候选用你领域的概念命名，而不是发明的类名："the Order intake module"，而不是 "the FooBarHandler"。
- 候选位于你最近编辑过的文件里，而不是仓库里没人碰的部分。
- 运行期间没有代码被改动。唯一的新文件是你临时目录里的 HTML 报告。
- 它在报告之后停下来，问你要哪个候选。它不会自行继续。
- 每张卡片以局部性或杠杆解释收益，并指出哪些测试会变简单，而不只是"this is cleaner"。
- 当你以一个持久的理由否决一个候选时，它提议记录一份 ADR，让下一次运行不再提出它。

## Where it fits

`improve-codebase-architecture` 是**周期性维护（periodic maintenance）**。你每隔几天在所有链条之外运行它，为工作排队，而不是去干活。它的邻居：

- [codebase-design](https://aihero.dev/skills-codebase-design) 拥有每个候选都要用的深度与接缝词汇。
- [grilling](https://aihero.dev/skills-grilling) 在你选中一个候选后走决策树。
- [domain-modeling](https://aihero.dev/skills-domain-modeling) 在你做决策的同时让 `GLOSSARY.md` 和 ADR 保持最新。

它的产出是一个想法，回到主构建流程的 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 或 [to-spec](https://aihero.dev/skills-to-spec) 处。它在主流程结尾的对应物是 [retro](https://aihero.dev/skills-retro)。这个技能改善 agent 工作其中的代码，`retro` 在一次构建之后改善它周围的环境（检查、标准、引导文件）。至于哪种情况用哪个技能，[ask-matt](https://aihero.dev/skills-ask-matt) 是覆盖整套技能的路由器。
