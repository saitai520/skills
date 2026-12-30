# mattpocock/skills 项目分析

分析日期：2026-12-30，基于 main @ 558baad。存放在仓库外，避免弄脏工作树。

## 一、治理评估

这是一个**个人策展型**技能仓库（PR 仅限协作者），治理强度对单人项目来说异常高。

### 做得好的

**1. 边界与准入**
- SCOPE.md 定义双重准入标准："真实会话中观察到的失败" + "符合哲学"，且"尺寸无关"，一个词的修复和重写走同一道门
- `.out-of-scope/` 逐条记录被拒绝的概念及理由，"已决定"的事不再重复争论
- 新技能提案直接关闭，防止范围膨胀

**2. 贡献流程**
- CONTRIBUTING.md 用分流表把 bug / 改动 / 提问 / 新想法分别路由，PR 只对协作者开放
- 专门一节管"AI 代写的 issue"：一问题一 issue、repro 优先、禁止粘贴整份 SKILL.md 重写
- `needs-info` 标签 14 天无回复自动关闭（needs-info.yml），清理流程自动化

**3. 发布与变更记录**
- changesets + GitHub Actions 自动开版本 PR，changelog 归因到 GitHub
- 每次行为变更都有 changeset 条目；决策用 ADR 记录（0001、0002）

**4. 多清单一致性（实测通过）**
- engineering 20 + productivity 7 = 27 个技能，与 plugin.json 的 skills 数组、docs 树一一对应；版本号 1.3.2 在两个 manifest 一致
- 唯一孤儿文档页 `docs/engineering/resolving-merge-conflicts.md` 是规定内的合法归档（v1.3.0 移除、页面保留并标注）

**5. 生命周期分层**
- 五个 bucket（promoted / misc 冻结 / in-progress beta / deprecated），文档树镜像 promoted 桶

### 风险与缺口

**1. 55 个未发布的 changeset 积压（最大问题）**
`.changeset/` 下积了 55 个 md 文件。变更已在 main 生效，但插件用户装的还是 1.3.2。发布是全自动的（merge 到 main 就触发），积压说明发版 PR 一直没被合并，流程卡在"人去点合并"这一步。

**2. CI 校验面窄**
check.yml 只跑 `check-frontmatter`。manifest 改动靠手工跑 `claude plugin validate . --strict`，四处清单一致性全靠约定。对一个一致性规则如此多的仓库，这些恰是最值得放进 CI 的 gate。

**3. Bus factor 1**
PR 不对外开放 + 单人策展是刻意的治理选择，代价是维护者停更即项目停更。`.out-of-scope/` 和 ADR 让项目被接手时仍可判断，算留了后路。

**总评**：准入、分流、记录、自动化四个维度都在 8/10 以上。短板集中在收尾环节：changeset 积压和 manifest 校验未进 CI，都是"规则写得好、最后一步靠人"。

## 二、架构视角

### 1. 这不是应用程序，是"配置即产品"

源代码是散文（SKILL.md），运行时是别人机器上的 AI agent，部署是把文本装进 `~/.claude/skills`。核心问题从性能、接口变成了**文本的一致性传播**。

### 2. 核心模式：单一事实源 + 多个投影

```
                skills/<bucket>/<skill>/SKILL.md   ← 唯一事实源
                          │
      ┌─────────┬─────────┼─────────┬──────────┐
      ▼         ▼         ▼         ▼          ▼
 plugin.json  README.md  bucket   docs/页面  ~/.claude/skills
(官方插件通道)(顶层索引)  README   (人类文档)  (symlink 本地安装)
```

AGENTS.md 的琐碎规则全部在守护同一条架构不变量：**投影不得偏离事实源**。一个编译器会从 AST 生成这些产物，而这个项目靠人工约定维护五份投影，CI 只把守其中一份（frontmatter）。

### 3. 桶不是目录分类，是发布渠道

| 桶 | 软件对应物 | 语义 |
|---|---|---|
| engineering/ productivity/ | stable release | 进插件、进文档、有维护承诺 |
| in-progress/ | beta channel | 公开可用、收集反馈、不承诺 |
| misc/ | frozen | 冻结，issue 一律关闭 |
| deprecated/ | archived | 只留尸体 |

移动一个技能 = 一次渠道升降级，触发一串投影更新。

### 4. 双通道分发拓扑

```
用户A (Claude Code) → claude-plugins-official → plugin.json@1.3.2   ← 版本化,滞后
用户B (其他agent)   → marketplace.json         → git pull 即最新    ← symlink,零滞后
用户C (本地开发者)  → link-skills.sh symlink   → git pull 即最新
```

关键洞察：symlink 通道的用户永远跑 main 上的最新文本，版本号对他们无意义。55 个 changeset 积压只对通道 A 是问题；真实代价是**插件用户的体验和 main 分叉了**。

### 5. 元数据层：调用契约

每个技能带两层机器可读元数据：frontmatter（Claude Code）+ `agents/openai.yaml`（其他 harness），共同定义技能是 user-invoked 还是 model-invoked。这是项目真正的"API 设计"：哪些技能允许 agent 自作主张触发。

### 6. ask-matt 是路由表

它自己不含行为，是全部用户可达技能的服务目录。架构上是派生索引，技能变动必须同步它；索引过期比没有索引更糟，因为它会把人指错路。

### 7. 治理层 = 这个项目的"测试策略"

- check-frontmatter CI = schema 校验
- SCOPE.md + `.out-of-scope/` = 准入测试
- changesets + ADR = 变更日志与决策记录

### 一句话

用 monorepo 发布 SDK 的架构，发布的产物是 prompt：skills/ 是源码，桶是发布渠道，五个投影靠约定同步，ask-matt 是服务目录，changeset 积压意味着 stable 通道用户正在用过期的产品。

## 三、engineering/ 与 productivity/ 两个桶

### 总览：两个有共享内核的限界上下文

```
engineering/ (20)                     productivity/ (7)
一条完整的软件交付流水线                围绕"人和 agent 的沟通"的工具集
想法→拷问→spec→票→实现→评审→PR→回顾    拷问、交接、教学、问卷、消除误解

    共享内核: grilling、GLOSSARY.md、writing-for-agents
```

grilling 放在 productivity（model-invoked），engineering 的 grill-with-docs 是它的组合品。writing-for-agents 是写这个仓库所有技能所用的方法论，自己吃自己的狗粮。

### engineering/：以斜杠命令为组合单元的 SDLC 流水线

```
/improve-codebase-architecture ──┐
/grill-with-docs ────────────────┼→ /to-spec ─→ /to-tickets ─→ /implement ─→ /code-review ─→ /pr
/wayfinder（超大工程,拆决策票）──┘                             └→ 内部驱动 /tdd
      ↑ 前置: /setup-matt-pocock-skills（一次性接线）
      ↑ 外围: /triage（issue 状态机）、/retro（回顾）
```

三个架构决策：

1. **组合而非复制。** implement 不自己定义怎么写测试，它驱动 `/tdd`、收尾调 `/code-review`；implement-spec 把票当任务图，沿就绪边界并行派子 agent。每个技能是深模块：小接口（一个斜杠命令），大行为。

2. **状态全部外置。** 技能本身无状态，共享状态活在用户的仓库里：GLOSSARY.md、ADR、issue tracker 的票和阻塞链接。setup-matt-pocock-skills 是"初始化连接池"的一次性安装技能。这让技能可移植。

3. **上下文窗口是被管理的稀缺资源。** handoff（压缩会话交接）和 wayfinder（超过一个 agent 会话能装下的工程拆成共享决策票地图）都在干同一件事：把 context window 当内存，把 issue tracker 当磁盘，显式设计换页。

### 调用契约：user-invoked vs model-invoked 是一条信任边界

| | user-invoked（只有人能触发） | model-invoked（agent 可自主触发） |
|---|---|---|
| engineering (11/9) | 有外部副作用的：to-spec 发布 spec、to-tickets 建票、triage 推移状态、implement 大规模改代码 | 纪律性的：tdd、diagnosing-bugs、code-review、prototype |
| productivity (5/2) | 重塑用户意图的：grill-me、teach | grilling、writing-for-agents |

规则：**改外部世界或重塑你的东西，人来按按钮；让 agent 干活更守纪律的东西，允许它自己对号入座。**

### productivity/：小，但它是语法层

7 个技能是 engineering 流水线赖以运转的沟通原语：

- grilling / grill-me：流水线最上游的"需求澄清编译器"
- to-questionnaire：把 agent 答不了的决策异步路由给唯一能答的人，人也被纳入了任务图
- wait-what：沟通失败时的重试机制（用你自己的 GLOSSARY.md 词汇重新解释）
- handoff：上下文序列化

engineering 处理"代码怎么交付"，productivity 处理"人和 agent 之间怎么对齐"，后者是前者的依赖。

### 一句话

engineering/ 是一条以斜杠命令为 API、以用户仓库为共享状态库、以上下文窗口为稀缺资源来显式管理的 SDLC 流水线；productivity/ 是它的沟通标准库。调用契约是这条流水线的权限模型。

## 未覆盖与风险

- 未逐个检查 SKILL.md 内部质量和 issue 区实际运行情况
- 投影同步靠人，投影加到第六份时人工同步会撑不住
- 这套架构强依赖作者个人的工作流哲学（先 spec 后票后实现），换团队直接装未必合身
