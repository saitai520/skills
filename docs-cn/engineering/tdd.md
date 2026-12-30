## 它做什么

`tdd` 以测试先行的方式构建功能或修复缺陷：先写一个失败的测试，再写刚好让它通过的代码，然后是下一个行为。它带着让这个循环产出值得保留的测试所需的标准：什么样的测试是好测试、测试放在哪里、mock 是干什么用的，以及让测试套件变得毫无价值的三种反模式。

它不会在你尚未同意的接缝处写任何测试。在任何测试存在之前，它会先列出打算在其上测试的公共边界，然后停下来等你确认。测试精力是有限的，这一步把它花在关键路径上，而不是每个边界情况上。`tdd` 还是一份**参考**，而不是驱动者。它包含循环的规则，而由别的东西（你自己，或 [implement](https://aihero.dev/skills-implement)）来运行应用这些规则的[会话](https://www.aihero.dev/ai-coding-dictionary/session)。

## 什么时候用它

输入 `/tdd`，或者当任务符合条件时[代理](https://www.aihero.dev/ai-coding-dictionary/agent)会自动用到它：以测试先行的方式构建功能或修复缺陷，或者当你说出 "red-green-refactor" 的时候。

当有一个具体的行为要构建，有输入和可观察的输出，而且你想要能经受重构考验的测试时，就用它。

| 你所处的情形 | 该去哪里 |
| --- | --- |
| 有明确定义输入和输出的行为（业务逻辑、请求/响应契约、转换、校验） | `tdd` |
| 行为还没有确定下来 | [to-spec](https://aihero.dev/skills-to-spec)，它会在写任何代码之前先就测试接缝达成一致 |
| 问题其实是接口的形状，而不是测试 | [codebase-design](https://aihero.dev/skills-codebase-design) |
| 你有一份 [spec](https://www.aihero.dev/ai-coding-dictionary/spec) 或[工单](https://www.aihero.dev/ai-coding-dictionary/ticket)，想让整个构建自动跑完 | [implement](https://aihero.dev/skills-implement)，它会按工单驱动 `tdd` |
| 配置、接线、粘合代码、类型注解、直接的 CRUD 委托 | 这里没有合适的；见下文的未覆盖空白 |

最后一行是一个真实的空白。这个技能决定接缝放在*哪里*，但其中没有任何东西决定一个变更是否*值得*走这个循环。如果把它用在一个没有独立事实来源可供断言的变更上，你会得到一个复述实现本身的测试。这正是该技能警告的同义反复反模式，只是从另一个方向撞上来的。它是 [issue #746](https://github.com/mattpocock/skills/issues/746)，目前仍然开放。在它关闭之前，这个判断由你自己做，或者把规则写进你的 `CLAUDE.md`。

## 前置条件

需要先安装 [codebase-design](https://aihero.dev/skills-codebase-design)。`tdd` 曾经自带深度模块和接口设计的笔记；v1.0 删掉了它们，改用共享的技能，`tdd` 现在使用它的接口设计词汇。其他没有什么；这个技能是[无状态](https://www.aihero.dev/ai-coding-dictionary/stateless)的，不写任何自己的文件。

## 循环，以及它运行的接缝

这个技能建立在三个术语之上。

**红-绿。** 写失败的测试，然后只写刚好让它通过的代码。不要为下一个测试之后的测试写代码。没有重构阶段。该技能在 2026 年 6 月移除了它，因为代理几乎从不执行这一步，也因为把评审和实现分成独立会话效果更好。重构属于 [code-review](https://aihero.dev/skills-code-review)。

**纵向切片。** 在一个接缝处写一个测试，然后写最小实现，再重复。第一个循环是一枚**[曳光弹](https://www.aihero.dev/tracer-bullets)**，端到端地验证一条路径。与之相反的是横向切片：先写所有测试，再写所有代码。批量写出的测试验证的是*想象中的*行为。它们检查的是事物的形状，而不是用户做什么，并且在你理解实现之前就把你绑定在某种测试结构上。

**预先约定的接缝。** 接缝是你观察行为的公共边界，无需伸进内部。这条规则没有例外。未经确认的接缝上不放任何测试。在完整链路中，接缝在更早的 [to-spec](https://aihero.dev/skills-to-spec) 阶段就约定好了："`/tdd` 被告知只在预先约定的测试接缝上工作，`/code-review` 检查是否只使用了约定好的测试接缝。" 单独调用时，`tdd` 会直接问你。

它为防止的三种反模式：

| 反模式 | 特征 |
| --- | --- |
| 与实现耦合 | 重命名一个内部函数测试就挂了，虽然行为并没有变。mock 内部协作者、断言调用次数、用数据库查询代替接口来验证。 |
| 同义反复 | 期望值用代码计算它的方式计算出来，所以测试天生通过。期望值必须来自别处：一个已知正确的字面量、一个手工演算的例子、spec。 |
| 横向切片 | 在任何实现之前先落下了一大批测试。 |

Mock 只用于系统边界：外部 API、时间、随机数，有时是文件系统或数据库。永远不要 mock 你自己的模块。

## 常见问题

**为什么它不重构？描述里写的是 "red-green-refactor"。**

因为重构步骤被移除了，而描述没有。移除是有意为之。代理几乎从不执行这一步，而且把实现和评审放在独立会话中效果更好。结果按教科书标准还算不算 TDD，比起这个循环能否产出更好的代码，并不那么重要。触发短语和正文之间的不一致已登记为 [issue #589](https://github.com/mattpocock/skills/issues/589)，仍然开放，所以 "red-green-refactor" 继续作为能触发该技能的短语生效。你得到的是红-绿，重构放在 [code-review](https://aihero.dev/skills-code-review)。

**它让我选一个测试接缝，而我完全不知道该选哪个。**

这是该技能被报告最多的摩擦点（[issue #607](https://github.com/mattpocock/skills/issues/607)）。提示只按名字列出候选接缝，没有任何关于每个接缝能捕捉什么、遗漏什么的信息，所以你是在标签之间做选择。目前还没有发布修复。实际的变通办法是在回答之前先问代理各选项的权衡：组件级接缝会遗漏什么集成接缝能捕捉的东西，它又慢多少。这也是链路在 `to-spec` 中提前就接缝达成一致的原因之一：在那里你看到的是整个特性，而不是一条提示。

**它在测试之前写了实现，尽管技能说先红。**

这会发生。有用户追问[模型](https://www.aihero.dev/ai-coding-dictionary/model)，得到了一个异常诚实的回答："我知道技能说'一次一个测试，看着它以正确的原因失败'。我读了。我只是回落到了我的习惯。" 该技能接受了这一点。没有任何指令能让代理 100% 遵守，而更严厉的措辞会限制代理的创造力，收益却很小。即使代理不严格遵循循环，这个循环仍然值得跑，因为整体结果仍然更好。如果某个切片对严格遵守有要求，就去盯着运行过程，而不是指望技能来强制执行。

**它应该先写浏览器或端到端测试吗？**

通常不该，而技能也不会阻止它。有用户报告代理先写了一个 Playwright 测试，然后花了一整个漫长的循环反复运行它，最后得出结论：*测试*对一个还不存在的功能是坏的。浏览器测试慢到红-绿反馈循环不再划算。在你的仓库 `CLAUDE.md` 中写明：浏览器测试放在行为工作之后。

**`/tdd` 会取代 `/implement` 或课程里的 `/do-work` 吗？**

不会。`/tdd` 记录方法论；`/implement` 是一个简单的工作→反馈→提交循环，是 `/do-work` 的直接替身。课程的单一 `/do-work` 步骤现在拆分到了 `/implement`、`/tdd` 和 `/code-review`。如果你在问对一张工单该跑哪一个，答案几乎总是 `/implement`。

**深度模块和接口设计的指引去哪了？**

在 v1.0 移进了 [codebase-design](https://aihero.dev/skills-codebase-design)，做了泛化，让多个技能共享一套词汇。`refactoring.md` 同时移出；重构现在是 [code-review](https://aihero.dev/skills-code-review) 的职责，那个技能带有 Fowler 的坏味道基线。

**它知道我的其他工单吗？**

不知道。对一张工单运行时，它可能提出属于兄弟工单的工作，因为它看不到问题图的其余部分（[issue #129](https://github.com/mattpocock/skills/issues/129)）。这不是 `tdd` 的职责。把 spec 和工单一起传进来有帮助；一开始就把工单切到合适的大小帮助更大。

## 怎样算起作用了

- 它在任何测试文件存在之前停下来，列出打算在其上测试的接缝，并等待。
- 一个测试出现，变红，得到刚好让它通过的代码，然后下一个测试才出现，而不是一批测试跟着一批代码。
- 测试名读起来是能力（"user can checkout with valid cart"），而不是内部细节（"checkout calls paymentService.process"）。
- 断言中的期望值是可以追溯到 spec 的字面量，而不是用代码计算它的方式重新算出来的值。
- 重命名一个内部函数，测试套件什么都不挂。
- Mock 只出现在外部边界（支付 API、时钟），从不包裹你自己的模块。

## 它在链路中的位置

`tdd` 运行在主链路的构建步骤之内；它不是一条独立的步骤：

```txt
grill-with-docs → to-spec → to-tickets → implement → code-review → retro
```

[to-spec](https://aihero.dev/skills-to-spec) 提前就测试接缝达成一致，[implement](https://aihero.dev/skills-implement) 按工单驱动 `tdd`，[code-review](https://aihero.dev/skills-code-review) 事后检查是否只使用了约定好的接缝，并且负责 `tdd` 不再做的那部分重构。它的另一个邻居是 [codebase-design](https://aihero.dev/skills-codebase-design)，即 `tdd` 所用的接缝和深度模块词汇的共同来源。你也可以单独使用它，只要有具体的行为要构建、且没有完整 spec 在场。当你不确定哪个技能适合你的情况时，[ask-matt](https://aihero.dev/skills-ask-matt) 会为你指路。
