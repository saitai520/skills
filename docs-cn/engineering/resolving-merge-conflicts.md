> **已归档。**该技能已在 v1.3.0 中从插件里移除，不再维护。没有替代品：没有专门技能时，agent 也能处理 merge 或 rebase 冲突。本页面仅为参考而保留。

## What it does

`resolving-merge-conflicts` 逐个 hunk 地处理一次进行中的 git merge 或 rebase，然后运行项目自己的检查，并以一次 commit 完成整个操作。

它拒绝把冲突当作纯文本问题来处理。在触碰一个 hunk 之前，它把每一侧都追溯到其**[primary source](https://www.aihero.dev/ai-coding-dictionary/primary-source)**（commit message、PR、原始 issue），这样它权衡的是两种意图，而不是两块文本，并且在两边兼容之处把两者都保留下来。在不兼容之处，它选择与本次 merge 声明的目标一致的那一侧，并说明取舍。它不会发明新行为来掩盖冲突，也从不使用 `--abort`。它总是把 merge 带到一个完成的 commit。

## When to reach for it

输入 `/resolving-merge-conflicts`，或者当任务符合条件时，[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 会自动使用它。

在 git 已经因为它自己解决不了而停下、留下冲突时使用它。它的范围只限于你眼前的冲突，不涉及冲突两侧的任何事：

| 你的处境 | 技能 |
| --- | --- |
| merge 或 rebase 进行中，工作树里有冲突标记 | 本技能 |
| merge 已完成，但代码出现了你看不出原因的异常 | [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs) |
| 规划如何切分工作以减少分支相撞 | 都不是：见下方的并行工作问题 |

## Primary sources over `ours` and `theirs`

这个技能存在的意义，就是阻止靠旗标解决冲突：用 `--ours`、`--theirs`，或者手动删掉看起来不那么重要的那块，让冲突标记消失、构建通过。那样的解决方案可以在语法上完美无缺，却仍然悄悄丢掉某个某人有意做出的修改。

你没有读过的意图，你无法保留它。所以工作先从历史（commit、PR、[ticket](https://www.aihero.dev/ai-coding-dictionary/ticket)）开始，然后才进入 diff。检查步骤的存在也是出于同一个原因。技能会找出仓库自己的[自动化检查](https://www.aihero.dev/ai-coding-dictionary/automated-check)并在提交前运行它们，因为在 git 里，merge 是最容易产出"同时满足两个分支、却通过不了任何一边测试"的代码的地方。

## Common questions

**Claude Code 自己处理冲突已经相当好了，为什么还需要一个技能？**

新增的价值在于"找出 primary source"和"运行反馈回路"这两步，否则你每次都得手动 prompt。一个没有被提醒的 agent 通常只凭 diff 就给出一个看似合理的解决方案，然后就此停住。这个技能的价值正是它不允许 agent 跳过的那两步：读出每一侧存在的原因，以及之后运行检查。相对于一个好的[模型](https://www.aihero.dev/ai-coding-dictionary/model)，这只是很小的增益，而这是有意为之。至少有一位读者预言，随着模型进步，这会变成一个整个技能层面的空操作。

**为了从源头上避免冲突，我该不该让并行 agent 别碰同一批文件？**

大体上不应该。在并行任务之间给文件划区，代价大于收益，因为 agent 处理 merge 冲突已经足够好，这个权衡不像看上去那么严苛。唯一值得保留的纪律是先做大型重构。一次大型重命名如果在十个分支已经从它分叉出去之后才合入，就是那种始终昂贵的情形。

来自一位用户关于并行 worktree 的报告的一个注意事项：当兄弟 [session](https://www.aihero.dev/ai-coding-dictionary/session) 各自在自己的树里完成一张 ticket 时，往回 merge 最好由写出该修改的那个 session 来做，因为只有它已经了解意图。如果最后由一个 agent 替所有人解决冲突，它就丢失了这个技能第 2 步不得不重建的[context](https://www.aihero.dev/ai-coding-dictionary/context)。

**为什么绝不使用 `--abort`？**

Abort 会丢掉已完成的解决工作，并让你在下一次尝试时面对同一个冲突，分毫未变。这个技能是为"merge 终将发生"的情形而写的。如果你已经决定它不该发生，那是一个应当在调用之前做出的决策，而不是循环内部的一个分支。

## It's working if

- Agent 在解决冲突时向你引用 commit message、PR 或 issue，而不只是 diff hunk。
- 每个 hunk 最终要么保留了两侧的行为，要么带有一条明确说明丢掉了什么以及为什么的注记。
- 结果里没有出现任何两个分支上都没有的东西。
- Agent 在提交*之前*（而不是在你发现东西坏了之后）找出 typecheck、测试和格式化并以绿色通过运行了它们。
- 操作完成时工作树干净，包括多 commit rebase 中剩余的每一个 commit。

## Where it fits

一个随时可用、不依赖任何其他技能的独立技能：git 停下来时开始，工作树干净且已提交时结束。它唯一真正的邻居是 [diagnosing-bugs](https://aihero.dev/skills-diagnosing-bugs)，后者在"merge 干净地解决了、但合并后的代码表现异常"时接管：那是一个诊断问题，不是冲突问题。它位于从想法到发布的主流程之外，所以它前后各运行什么，以 [ask-matt](https://aihero.dev/skills-ask-matt) 这张地图为准。
