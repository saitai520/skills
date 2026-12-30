## What it does

`pr` 定义了 pull request 正文的形态：一段展示变更的 **Summary**、证明它能正常工作的 **Evidence**，以及对合入风险的 **Merge Danger** 判断。它是一个格式参考，不是一套流程。它不会推送分支、打开 PR，也不会决定 PR 里放什么。它告诉[agent](https://www.aihero.dev/ai-coding-dictionary/agent)在撰写正文时，正文应当长什么样。

摘要应该是可视化的，而不是一段文字。默认的 PR 正文用散文描述 diff，而它选择能说清关键点的**最小视图**（伪代码、调用树、组件树、文件树、Mermaid 图，或一个定形的 diff），并让周围的文字保持简短。审阅者已经打开了 diff，所以正文要在他们细读之前先展示 diff 的形状。

## When to reach for it

输入 `/pr`，或者当 [agent](https://www.aihero.dev/ai-coding-dictionary/agent) 在撰写 PR 正文时自动使用它。

| 你的处境 | 使用 |
| --- | --- |
| 分支已就绪，需要一份审阅者能快速浏览的正文 | `pr` |
| 代码已写完，但还没有人审阅过 | 先用 [code-review](https://aihero.dev/skills-code-review)，再用 `pr` |
| PR 已打开，review 意见不断回来 | 这套技能里暂时没有对应的；`pr` 只负责写正文 |

## The template

三个部分，按此顺序：

- **Summary**：一个或多个小型可视化，每个都紧挨着它所支撑的简短文字。用一个，偶尔用几个，极少全用。只保留审阅者需要的调用、文件、props 和边界。
- **Evidence**：前后对比。当变更是视觉上的、且[环境](https://www.aihero.dev/ai-coding-dictionary/environment)能截图时，截图是最有力的证据。否则，用那条之前失败、现在通过的精确测试（写成伪代码），或发生变化的控制台输出。
- **Merge Danger**：这次变更是**单向门**还是**双向门**，以及它的**影响半径**。双向门回退成本低；单向门（破坏性迁移、移除公开 API、难以逆转的决策）则不然。影响半径要指出如果变更错了什么会被破坏：布局偏移、API 的调用方、移动端响应式。

单向/双向判断是其中的核心思想。它把"这个改动合并安全吗？"从一种直觉变成审阅者可以反驳的明确主张。它也告诉审阅者该把[人工审查](https://www.aihero.dev/ai-coding-dictionary/human-review)的精力花在哪里。影响半径小的双向门可以扫一眼，单向门则要慢慢读。

## Common questions

**能相信 agent 自己给出的单向/双向判断吗？**

不能盲信，而这正是要把它写明的原因。写这个变更的 agent 正是给它打分的那个，所以当它说"双向门，影响半径小"时要最警惕。diff 也常常掩盖一个变更是否可逆。正如一位用户所说，"回滚一个 commit 并不会撤回已经发出的一批邮件"，而且一个加了开关的上线也只在第一次写入落进新格式之前才保持双向。这个技能给 agent 的是一个定义（破坏性操作和难以逆转的决策是单向门），而不是一份清单，所以要最仔细地核查 Merge Danger 那一行。两件事有帮助：确保 agent 面前有 [ticket](https://www.aihero.dev/ai-coding-dictionary/ticket) 或 [spec](https://www.aihero.dev/ai-coding-dictionary/spec)，而不只是 diff；并且把你的仓库一贯视为单向门的变更（schema 迁移、任何对外发布或删除数据的操作）写下来，放在 agent 能在做出判断之前读到的地方。

**它会替我打开 PR 吗？**

不会。`pr` 只覆盖正文。[implement](https://aihero.dev/skills-implement) 的最后一步是提交到当前分支。关于增加一个打开 PR 的技能或选项（比如一个 `/to-pr`，或让 `implement` 打开 PR 而不是仅提交）的请求仍是悬而未决的提案。一位用户的变通办法是在本地用一句话覆盖 `implement`，让它去打开 PR。[implement-spec](https://aihero.dev/skills-implement-spec) 是例外：当你的 issue 跟踪器通过 PR 关闭工作，或者你主动要求时，它会打开一个 draft PR。由于 `pr` 是 model-invoked 的，只要你让 agent 打开 PR，它就会用这个形态来写正文。

**它会不会又产出一大堆文字和图表？**

这个技能的设计就是为了避免这一点，但仍可能发生。用户对 agent PR 正文的抱怨是一致的："总结很长，而我只需要知道改了什么、如何验证过、可能破坏什么、合并是否安全。"技能告诉 agent 跳过开场白、保持散文简短、选择最小视图，通常是一个可视化，极少全用。如果你还是得到一摞图表，那是 agent 忽略了这些要求。如果正文很大是因为 diff 本身很大，那问题在于 PR 的体量，`pr` 不会替你拆分它。

**我的仓库已经有 PR 模板了，以哪个为准？**

默认情况下，谁也不赢。`pr` 有自己的模板，不会去找 `.github/pull_request_template.md` 或类似的文件。有几位用户请求技能改用仓库的模板。如果你什么都不做，agent 对同一份文档就有两套互相竞争的指令。请在仓库的 agent 文档里解决它，比如先填仓库模板，再把 Summary、Evidence 和 Merge Danger 放在它下面。

**输出是 HTML 吗？为什么 Mermaid 图没有渲染？**

输出是一份 markdown 格式的 PR 正文，不是 HTML 页面。GitHub 和 GitLab 会在 PR 描述里渲染 Mermaid 代码块，但终端不会，所以当 agent 还在本地展示给你看时，图只是一段原始文本。CLI 类 harness 的用户用过 ASCII Mermaid 渲染器，或让 agent 把一份 HTML 版本附到 PR 上作为变通。Mermaid 只是六种视图之一。调用树、文件树或定形 diff 在任何地方读起来都一样。

**它能处理回来的 review 意见吗？**

不能。它写完正文就停。用户不止一次请求提供一个办法来分拣来自其他开发者或 review 机器人的意见（哪些值得处理，哪些根本不是问题）。这个技能不做这件事。

**随着 PR 的变化，它会保持正文更新吗？**

不会。它只在某个时间点写一次正文，而一个在 review 中继续变化的 PR 会让正文过时。在大改动之后，让 agent 重写正文即可。Agent 又在写一次 PR 正文，所以会使用同样的形态。

**我的变更没有 UI，Evidence 里放什么？**

除了截图以外的一切。只有当变更是视觉上的，截图才是最有力的证据。对于迁移、后台任务或重构，证据是那条之前失败、现在通过的精确测试，或发生变化的控制台输出。"测试全绿"本身只是一个主张，不是前后对比。

**它能把正文标记为 LLM 撰写的吗？**

本身不能。一位用户的做法是在仓库的 agent 文档里写一条长期指令：agent 写的每个 issue、评论和 PR 都以一行披露声明结尾。这条规则应该放在仓库里，因为它覆盖 agent 发布的所有内容，而不是放在只针对一种文档的模板里。

## It's working if

- 不打开 diff，仅凭 Summary 的可视化就能看出 PR 改了什么。
- 正文没有开场白：直接从 Summary 标题开始。
- Evidence 部分展示前后对比，而不是一句"测试通过"的主张。
- 每个 PR 都给出单向/双向判断和影响半径，而你放慢速度的正是那些单向门。

## Where it fits

当构建以 pull request 的形式发布时，`pr` 位于 review 和 retro 之间：`to-spec → to-tickets → implement → code-review → pr → retro`。它是 model-invoked 的，所以在这条链之外，只要 agent 撰写 PR 正文，它也会自行触发。

- [code-review](https://aihero.dev/skills-code-review) 在它之前运行，因为 PR 正文应当描述一段已经被审阅过的 diff。
- [implement](https://aihero.dev/skills-implement) 产出正文所描述的那些 commit。

当你不确定当前情况需要哪个技能时，[ask-matt](https://aihero.dev/skills-ask-matt) 会在整套技能中为你路由。
