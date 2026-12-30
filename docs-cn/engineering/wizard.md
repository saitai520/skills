## What it does

`wizard` 生成一个交互式的 bash 脚本，逐步引导人完成一个手动流程：配置第三方服务、运行一次性迁移、把项目从状态 A 迁移到状态 B。它会打开每个 URL，告诉你该点击什么、复制什么，捕获返回的值，并写入 `.env` 文件和 GitHub Actions secrets。

[agent](https://www.aihero.dev/ai-coding-dictionary/agent) 只负责写脚本，从不运行它。运行的人是你，在你自己的机器上。wizard 是一个程序，不是一份指令清单。脚本按顺序执行每一步，并保存你输入的值。你的任务就是点击、粘贴、按回车。

## When to reach for it

你可以输入 `/wizard`，agent 也会自行调用它。当它遇到一个必须由你完成的步骤（一个它无法生成的密钥、一个它无法点击的控制台）时，它会为你构建一个 wizard，而不是把指令写进聊天记录里任其滚出视野。

当挡住你的下一步是"跑一趟控制台"时，就该用它：

| 场景 | wizard 做什么 |
| --- | --- |
| 新开发者需要先配置六个服务，应用才能启动 | 按顺序打开每个控制台，捕获密钥，写入 `.env` 和 CI |
| 一次性迁移需要按特定顺序拨动开关 | 把不可逆的步骤安排在确认门之后 |
| 项目需要一次性从状态 A 迁移到状态 B | 引导完成整个迁移，并报告它无法完成的部分 |
| 你正准备把这些步骤写进 README | 改为写一个可执行版本，当某一步过时时它会明显失败 |

不要用它来*决定*要构建什么；那是 [grill-with-docs](https://aihero.dev/skills-grill-with-docs) 和 [to-spec](https://aihero.dev/skills-to-spec) 的工作。

## Prerequisites

生成 wizard 本身没有前置要求。它写的脚本运行在 bash 上，当某个 stage 要设置 GitHub secret 或 variable 时会使用 `gh`。如果 `gh` 缺失或未认证，运行不会失败：该 stage 显示一条警告，结尾的总结会告诉你需要手动设置哪些内容。

## Stages

**stage** 是一屏内的一个聚焦任务。脚本会在每个 stage 之间清屏，所以超出一个屏幕的 stage 会丢失滚出去的部分。你按依赖顺序编排 stage，并设置 `TOTAL_STAGES`，它驱动进度显示。

[skill](https://www.aihero.dev/ai-coding-dictionary/skill) 在写任何脚本之前先界定整个流程。它读取仓库而不是冷启动地问你：`.env*`、`docker-compose*`、框架配置，以及 `.github/workflows/` 里的每一处 `secrets.*` / `vars.*` 引用。每一处引用都是 wizard 必须产出的一个值。然后它展示排好序的 stage 清单供你确认。只有在你确认之后，它才会把每个 stage 映射到人实际要走的精确路径（"Dashboard → Developers → API keys → Reveal test key → copy"）。在它不了解当前 UI 的地方，它会问你或查文档，而不是凭空捏造点击路径。

对每个捕获的值，界定阶段会决定它去哪里：

| 去向 | 时机 |
| --- | --- |
| 仅 `.env` | 本地开发需要，CI 不需要 |
| GitHub secret | CI 读取它，且它是敏感的 |
| GitHub variable | CI 读取它，且它是公开的 |
| `.env` 和 secret 都要 | 本地开发和 CI 都需要 |
| 哪里都不去 | 该 stage 是一个纯粹的动作：拨一个开关、升级一个套餐 |

## The template already solves the UX

[模板](https://github.com/mattpocock/skills/blob/main/skills/engineering/wizard/template.sh)自带了完整的体验：带剩余时间的进度、确认门、跨平台 URL 打开（包括 WSL）、密钥的隐藏输入、幂等的 `.env` upsert、`gh secret` / `gh variable` 写入，以及对所有它不得不跳过内容的收尾总结。`STAGES` 标记之上的所有内容都是固定的库，在每个 wizard 中完全相同，从不手工编辑。正因为这个库从不变，每个 wizard 的行为都一致。每个 wizard 唯一的工作是界定流程并编排它的 stage。

写 wizard 的 agent 从不端到端运行它，因为脚本会打开浏览器并等待人类输入。agent 改为静态检查它：`bash -n`、可用的地方跑 `shellcheck`，以及一条追踪：每个值都落在界定阶段指定的位置，每个 `set_secret` 名称都对应 CI 中一处真实存在的 `secrets.*` 引用。所以第一次运行是你的，而那次运行就是测试。

## Ephemeral by default

| 你手里有什么 | 对脚本做什么 |
| --- | --- |
| 一次性迁移、个人配置、不会重复的迁移过程 | 存到一个临时路径或 `scripts/`，运行，删除 |
| 仓库的下一个人也会需要的配置路径 | 提交它并从 README 链接，让他人直接运行脚本，而不是重新问 agent |

## Common questions

**我的 API 密钥会进入模型的上下文吗？**

不会。agent 写脚本；它不运行脚本。脚本由你自己运行，它用隐藏的终端输入捕获密钥，并直接写入 `.env` 或 `gh secret`。wizard 是一个 CLI，模型与它没有连接。这只对 wizard 在运行时捕获的值成立。如果你在界定流程时把密钥粘贴进聊天，那它就在[上下文](https://www.aihero.dev/ai-coding-dictionary/context)里，和任何其他粘贴的文本一样。

**我能回去修正一个输错的值吗？**

运行中途不能。没有返回键。stage 只向前跑，第 3 步答错意味着 Ctrl-C 然后重跑。重跑很便宜，因为已写入 `.env` 的值会作为默认值回显给你，所以你在答对的 stage 一路按回车，只重新输入错的那一个。发布周就有用户提出这个需求，至今仍未实现："loved it! One thing though, is there a way to go back and correct what you've entered?"

**它知道我已经设置过什么吗？**

部分知道，且比发布时的反响所假设的要少。它在提问之前先读仓库（你的 `.env` 文件、`docker-compose`、框架配置、CI 中的 `secrets.*` 引用），所以它的范围只覆盖缺失的值，而不是像 README 那样从零开始。它不做的是检查第三方服务。如果某个密钥已经在你的 `.env` 里，wizard 会把它作为默认值回显，按回车即保留；如果你已经创建了 Stripe 账户但从未保存密钥，wizard 仍会把你送到控制台去取。

**在 grilling 和 spec 之后，它位于工作流的哪个位置？**

没有特定位置。它是一个独立工具，不是链条中的一步。常见的猜测是 `/grill-with-docs → /to-spec → /wizard`，这个顺序没问题，但它的触发条件是"出现了一个手动流程"，这可能发生在任何时点：开始之前、构建中途，或上线很久之后。它也可以作为发现工具。界定阶段会在你投入工作之前找出任务的隐藏前置条件，比如你没想到的那三个 API 密钥。

**它在 Claude Code 之外能用吗？**

脚本能。它是纯 bash，无论哪个 [harness](https://www.aihero.dev/ai-coding-dictionary/harness) 生成的，运行方式都一样。skill 本身是 model-invoked，所以它在所有地方都可见：在 Claude Code 里输入 `/wizard`，在 Codex 里输入 `$wizard`，或者直接描述你卡住的配置。model-invoked 也让它避开了 [#693](https://github.com/mattpocock/skills/issues/693)：Claude 的桌面端和网页端会从 [model](https://www.aihero.dev/ai-coding-dictionary/model) 的列表中丢掉 *user-invoked* 技能，并报告它们未安装。

**它以前不是 user-invoked 的吗？**

曾经是。现在是 model-invoked，所以 agent 在遇到必须由你完成的步骤时会自行调用它。你以前能做的事没有任何一件失效。模型调用让 agent 和你都能调用这个技能，所以 `/wizard` 的行为与之前一致。这次改动修复了一个失败模式：以前，构建中途撞上凭证墙的 agent 会把六个编号步骤倒进聊天让你手工照做。现在它写一个 wizard。

**它以前在 `in-progress/` 里。现在在哪？**

`engineering/`，从 v1.2 起。它从 beta 桶毕业，随插件一起发布，所以它和其余已转正的技能一起到来，无需单独安装。毕业时它的行为没有变化。

## It's working if

- 在任何脚本存在之前，你会看到一份排好序的 stage 清单、每个 stage 产出的值，并被要求确认。
- 每个 URL 都在索要该页面的值之前打开。你从不会被要求粘贴一个你还没被送去取的东西。
- 密钥是盲打的。没有任何敏感内容回显到你的滚动缓冲里。
- 每个 stage 都在一屏内。你还需要的任何内容都不会滚走。
- Ctrl-C 后重跑会从上次停下的地方继续，已保存的值作为默认值回显。
- 最后一屏列出它写了什么，并单独列出它做不到、需要你手工收尾的部分。

## Where it fits

`wizard` 是一个随时可用的独立工具，守在自动化终止、必须由人来点击的那条线上。它最近的邻居是 [setup-matt-pocock-skills](https://aihero.dev/skills-setup-matt-pocock-skills)，因为两者存在都是为了把仓库带到可用状态。后者配置这套技能本身，而 `wizard` 为其他一切生成配置路径。它还与 [implement](https://aihero.dev/skills-implement) 搭配：当构建落地一个需要凭证或手动切换的功能时，一个 wizard 覆盖只有人能做的步骤。当你不确定哪个技能适合当下，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你路由。
