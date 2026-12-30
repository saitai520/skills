## 它做什么

`triage` 处理你项目跟踪器上的 issue。它让每个 issue 经过一台由**分诊角色**（一个类别角色和一个状态角色）组成的小状态机。每个 issue 最终成为一份 agent-ready 简报、一个给报告者的具体问题，或者一个带记录理由的已关闭 issue。

它只用于**不是你创建**的 issue。也就是原始缺陷报告、收到的功能请求，或是不请自来的外部 pull request：以报告者留下的任意形状从外部进入跟踪器的工作。来自 [to-tickets](https://aihero.dev/skills-to-tickets) 的[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)已经是 agent-ready 的，所以对它们跑 `triage` 是浪费工作。规则很简单：`/triage` 只用于外部进来的 issue，不用于你自己创建的 issue。

它也不同于手工打标签，因为它先给出建议然后等待。它会给出它的类别和状态判断及理由，加上它在代码库里的发现，在你发话之前什么都不应用。

## 什么时候用它

你通过输入 `/triage` 然后用平实的语言描述你想做什么来调用它。[代理](https://www.aihero.dev/ai-coding-dictionary/agent)不会自行用到它。例如："给我看所有需要我关注的东西"、"看看 #42"、"把 #42 移到 ready-for-agent"。

| 你手上有什么 | 该去哪里 |
| --- | --- |
| 一个装满别人原始报告的跟踪器 | `/triage` |
| 你自己的一个粗略想法，什么都没写下来 | [grill-with-docs](https://aihero.dev/skills-grill-with-docs) |
| 一场敲定好的对话要变成 [spec](https://www.aihero.dev/ai-coding-dictionary/spec) | [to-spec](https://aihero.dev/skills-to-spec) |
| 一份 spec 要切成 agent-ready 工单 | [to-tickets](https://aihero.dev/skills-to-tickets) |
| 一个已确认、需要根因而不是标签的缺陷 | [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) |

## 前置条件

`triage` 读写你的问题跟踪器，所以 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills) 必须先配置好该跟踪器及其标签词汇。下面的角色名是**规范的**。你的跟踪器里的标签字符串可以不同，setup 提供映射。如果你的跟踪器已经精确使用规范名，就没有要映射的，也没有要配置的。

跟踪器配置还决定外部 pull request 是否算作请求入口，以及谁算外部。该开关默认关闭，setup 不再询问。要把 PR 纳入范围，在 `docs/agents/issue-tracker.md` 里打开它。

## 状态机

每个经过分诊的条目最终恰好有一个类别角色和一个状态角色。类别有两个：`bug`（有东西坏了）和 `enhancement`（新功能或改进）。状态有五个：

| 状态 | 含义 |
| --- | --- |
| `needs-triage` | 你需要评估它。未打标签的 issue 通常先落在这里。 |
| `needs-info` | 等报告者。对方回复后回到 `needs-triage`。 |
| `ready-for-agent` | 完全明确，附带代理简报。[AFK](https://www.aihero.dev/ai-coding-dictionary/afk) 代理可以接手。 |
| `ready-for-human` | 同样的简报，外加为什么代理做不了：需要判断、需要外部访问、需要手动测试。 |
| `wontfix` | 已关闭，理由已记录。 |

这就是全部词汇。每个条目恰好一个状态角色的规则让查询保持简单。这些状态也是该[技能](https://www.aihero.dev/ai-coding-dictionary/skill)被要求最多的区域。用户要求过：为已明确但被另一个 issue 阻塞的工作设一个状态，为等待未来触发点的工作设一个 `deferred` 状态，以及一个终态 `implemented`。这些都还没有发布。见下方的问题。

`wontfix` 有三种情形。区别很重要，因为其中只有一种会写进知识库：

| 你为什么关闭它 | 会发生什么 |
| --- | --- |
| 已经实现 | 一条评论指向该功能已存在的位置。不会写入 `.out-of-scope/`，因为这是一个已构建的功能，不是被拒绝的，往那里放文件会破坏去重检查。 |
| 被拒绝的缺陷 | 礼貌地解释，然后关闭。 |
| 被拒绝的功能 | `.out-of-scope/` 里放一个文件，从关闭评论里链接过去，然后关闭。 |

`.out-of-scope/` 里每个被拒绝的**概念**一个 markdown 文件，不是每个 issue 一个。每个文件是一份简短的设计文档，不是一行数据库记录。它写明拒绝了什么、为什么，并列出每个请求过它的 issue。`triage` 在评估任何东西之前先读完整个目录。它按概念匹配，不按关键词，所以 "night theme" 能匹配 `dark-mode.md`。当它找到匹配时，它会给你看旧决定并问你是否仍然同意，而不是从头再争论一遍这个请求。

## 简报之前先验证

在任何[拷问](https://www.aihero.dev/ai-coding-dictionary/grilling)之前，`triage` 先检查这个主张是否成立。对缺陷，它按报告者的步骤复现。对 PR，它检出分支并运行相关测试。然后它报告三种结果之一：

- 已确认，附代码路径。
- 无法复现。
- 细节不足，无法尝试。这是最强的 `needs-info` 信号。

同一轮里，它对代码库再跑两项检查。**冗余**检查问这个功能是否已经实现，按领域概念搜索，而不是按报告者的措辞。**既往拒绝**检查问 `.out-of-scope/` 是否已经说过不。两项检查都很便宜，任何一项命中都会产生一个 `wontfix`。

所有这些工作都是为了成就一个产物：**代理简报**。这是 `triage` 在一个 issue 移到 `ready-for-agent` 时发布的结构化评论。`triage` 发布之后，简报就是契约，原始报告只是背景。简报要的是**耐久**而不是精确，因为一个 issue 可能在 `ready-for-agent` 上停留数周而代码在变。所以简报点名类型、签名和行为契约，绝不写文件路径或行号。一次确认过的复现能造出比猜测强得多的简报。

## PR 是一份带着代码的 issue

如果跟踪器把外部 pull request 视为请求入口，它们走同一台机器，用同样的类别、状态和转换。这些状态施加于 diff。`ready-for-agent` 意味着简报已附上，代理应该在代码上迈出下一步。`ready-for-human` 意味着一个人可以合并它。PR 上的简报描述的是对现有 diff 还剩什么要做，而不是如何从零构建这个东西。

发现功能只显示*外部* PR，因为协作者进行中的分支不是分诊工作。这个过滤只作用于发现。如果你明确点出一个 PR，`triage` 会处理它，无论作者是谁。

## 常见问题

**我跑了 `/to-spec` 和 `/to-tickets`，现在那些工单堆在那里没人分诊。我该对它们跑 `/triage` 吗？**
不要。它们已经是 agent-ready 的。`to-tickets` 发布它们时就打上了 `ready-for-agent` 标签，AFK 运行器无需再跑一轮就会拾取它们。遇到这个的用户跑完了 spec 流程、看到输出上有 `needs-triage`，于是他们的 AFK 运行器忽略了所有东西。`triage` 是外来工作的入口匝道。spec 流程是你自己发起的工作的车道。两条车道在 `ready-for-agent` 汇合，不会更早。

**现在有了 `to-spec` → `to-tickets` → `implement` 流程，`triage` 还有用吗？**
只有当你有外部流入的工作时。`triage` 比那个流程更早，而且做的是不同的工作：它处理别人登记的报告。如果跟踪器里的一切都来自你自己的规划，你会很少用到它。如果你维护任何公开的东西，或者你的团队向你报缺陷，那就是这项工作的起点。主要用途是接收外部贡献者 issue 的开源仓库。

**代理试图应用 `ready-for-agent`，`gh` 说这个标签不存在。**
这是一个已知的未修复缺陷（[#616](https://github.com/mattpocock/skills/issues/616)）。`setup-matt-pocock-skills` 把标签词汇写进 `docs/agents/triage-labels.md`，但不会在你的跟踪器里创建这些标签。用 `gh label create` 或跟踪器的界面，自己一次性创建五个状态标签和两个类别标签，报错就消失了。该 issue 链接到一个尚未合并的社区修复分支。

**五个状态不够。阻塞、延迟、已实现这些呢？**
这是该技能被登记最多的缺口。它以三种形式出现：

- 一个 issue 完全明确，但要等另一个 issue 关闭（[#139](https://github.com/mattpocock/skills/issues/139)）。报告者说 `ready-for-agent` 在那里"技术上成立"却有误导性，于是代理接手后卡住。
- 打算做的未来工作，但要等一个触发点，所以尚不可行动（[#297](https://github.com/mattpocock/skills/issues/297)）。
- "已实现，等待验证"的终态。没有它，AFK 运行器会把已完成的工单再排队一次。

阻塞情形被承认为真实需求，但名字未定（`blocked` 还是 `paused`）。这些都还没有发布。作为变通，人们在类别旁边加一个仓库本地的额外标签。状态槽里于是放着一个准确的值，但技能不知道那个额外标签的存在。有一个社区 fork 走得更远，加了 `needs-slicing`、`tracking` 和工作量标签。那有效，但它属于那个 fork，不属于这个技能。

**这和 `/diagnosing-bugs` 有什么不同？**
这里的验证步骤是刻意浅的。它回答"这是真的吗，大致在哪里"，不找根因。如果一个缺陷在几分钟内无法按报告者的步骤复现，就用 `needs-info`，或者如果你现在就想调查它，就用 [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs)。两个技能的文本都还没提到对方。有用户报告了这个缺口，它仍然开放。

**我能把整个 backlog 都指给它然后让它跑吗？**
可以这么要求，但要盯着它读了什么。"给我看需要关注的东西"这一轮是用于*筛选*的廉价列表。你挑一个 issue，然后 `triage` 才为那个 issue 收集完整的[上下文](https://www.aihero.dev/ai-coding-dictionary/context)。如果你一次跨二十个 issue 运行它，代理可能把那份廉价列表当作唯一证据而不告诉你。列表返回 issue 正文但不返回评论。有用户正好撞上这个。三个 issue 都已经有评论写着"已修复，建议关闭"，而三个全都拿到了新的代理简报。批量跑的时候，明确说明它必须读每个 issue 的评论。

**它能配合 Linear，或 GitHub Issues 以外的东西吗？**
能。跟踪器是配置，不是硬编码假设。有人在 Linear（通过 `linear` CLI）、GitLab 和 `.scratch/` 下的纯 markdown 文件上运行它。常见的分工是 Linear 管问题和规划，GitHub 管代码和 PR。说"issue tracker"的技能映射到 Linear，说 "PR" 的技能映射到 GitHub。本地 markdown 跟踪器有一个未修复的模板缺陷：生成的文件可能把验收标准写两遍，一遍在顶层，一遍在代理简报里（[#200](https://github.com/mattpocock/skills/issues/200)）。

## 怎样算起作用了

- 它碰过的每个条目最终恰好有一个类别角色和一个状态角色，从不是零，也从不是两个冲突的状态。
- 它给你带理由的建议然后停下。它不会自己重打标签然后继续。
- 在任何东西到达 `ready-for-agent` 之前，它复现了缺陷，或检出并运行了 PR。
- 它写的简报点名类型和行为，不含文件路径和行号。
- 当你六个月前拒绝过的请求再次出现时，它会告诉你，并引用旧理由，而不是重新分诊一遍。
- 它发布的每条评论都以 `> *This was generated by AI during triage.*` 开头。

## 它在链路中的位置

`triage` 是一条**入口匝道**，不是主链路中的一步。主流程从你自己的一个想法开始（grill、spec、工单、实现、评审）。`triage` 是给来自别人的工作准备的并行车道。两条车道在同一处汇合：一个标着 `ready-for-agent`、带着简报的 issue。[implement](https://aihero.dev/skills-implement) 拾取它的方式与拾取来自 [to-tickets](https://aihero.dev/skills-to-tickets) 的工单相同。当一个请求需要更多细节才能被 `triage` 简报时，`triage` 会同时运行 [grilling](https://aihero.dev/skills-grilling) 和 [domain-modeling](https://aihero.dev/skills-domain-modeling)，一次一轮提问，在你做决定的同时把它们记进 `GLOSSARY.md` 和 ADR。当你不确定自己在哪条车道上时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
