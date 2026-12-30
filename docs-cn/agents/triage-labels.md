# 分诊标签（Triage Labels）

各技能在讨论时使用五个规范的分诊角色。本文件将这些角色映射到本仓库 issue 跟踪器中实际使用的标签字符串。

| mattpocock/skills 中的标签 | 我们跟踪器中的标签 | 含义 |
| -------------------------- | -------------------- | ---------------------------------------- |
| `needs-triage`             | `needs-triage`       | 维护者需要评估此 issue |
| `needs-info`               | `needs-info`         | 等待报告者提供更多信息 |
| `ready-for-agent`          | `ready-for-agent`    | 已完整定义规格，可供 AFK agent 使用 |
| `ready-for-human`          | `ready-for-human`    | 需要由人来实现 |
| `wontfix`                  | `wontfix`            | 不会处理 |

当某个技能提到一个角色（例如"打上 AFK-ready 分诊标签"）时，请使用本表中对应的标签字符串。

在选定状态之前，请依据 [`SCOPE.md`](../../SCOPE.md) 对每个 issue 做判断。被拒绝的 issue 以 "not planned" 状态关闭。
