# Parley

**让模型的自动审查可见、可问。**

parley 是跨越战线的一次交涉：双方都有发言权。在这里，模型既能看到自己正被审查，也能向审查者追问原因。

Parley 为 DeepSeek Harness 自带的「自动审查」权限预设（`@deepseek-ai/dsh-experimental-auto-review`）做一层旁挂增强。它不替换该插件、不改变其审查逻辑、也不修改已安装的 Harness。

包名与 Cordis 行仍为 `dsh-auto-review-dialog`；**Parley** 是项目名。

[English](README.md)

## 它解决的问题

在官方自动审查预设下：

- 模型只能看到两个权限投影——沙箱策略（`danger-full-access`）和审批策略（`ask`），完全不知道每次调用前还有一个 LLM 审查者；
- 拒绝以一句固定文案到达模型，而审查者的真实理由被存成面向用户的结构化详情，明确不进入模型内容；
- 审查者只进行一轮、只返回严格 JSON，模型无法追问原因，也无法问"缩小范围是否可行"。

## 它补充的能力

| 能力 | 机制 |
|---|---|
| 模型知道自动审查已生效 | 一段 `systemPrompt.context()`，order 116，仅在会话预设为 `auto` 时输出 |
| 审查者的理由到达模型 | `tools/post-execute` 把理由追加到失败调用的模型可见结果 |
| 模型可向审查者有界追问 | `auto_review_dialog` 工具（每次拒绝最多 3 轮） |

## 装上之后到底会发生什么

**Parley 不增加审查步骤，也不取消弹窗。** 在默认的 `ask` 策略下，审查者拒绝之后**仍然会弹出审批框**，和装之前完全一样。只有在这次审批中被拒绝时，审查者的理由才会到达模型。

一次被拒调用，逐步展开：

| 步骤 | 装 Parley 之前 | 装 Parley 之后 |
|---|---|---|
| 1. 模型发起工具调用 | 派发 | 不变 |
| 2. 审查者判定 | `allow` → 执行；`deny` → 弹审批 | 不变 |
| 3. 弹窗出现 | 你批准或拒绝 | **不变：同一个弹窗、同样两个按钮** |
| 4a. 你**批准** | 调用执行，模型看到正常结果 | 不变——模型仍只看到正常结果，不会知道审查者曾经反对 |
| 4b. 你**拒绝** | 模型看到 `the user rejected tool "x"`，别无其它 | 模型看到那句话，**外加审查者的理由原文** |
| 4c. 策略为 `never`（完全不弹窗） | 模型看到一句固定拒绝文案 | 模型看到那句固定文案，**外加审查者的理由原文** |
| 5. 模型想进一步追问 | 做不到 | `auto_review_dialog`，最多 3 轮，不执行任何东西 |

理由各自从哪来：

| 情形 | 来源 |
|---|---|
| `never` 下的最终拒绝（`AUTO_REVIEW_DENIED`） | 自动审查插件写入的 `tool/result.error.info.reason` |
| `ask` 下审批被拒（`APPROVAL_REJECTED`） | 该调用对应的 `approval/asked` 审计事件，其 `reason` 由审查者撰写 |

两者都在 `tools/post-execute` 读取，因此不依赖中间件顺序，也不需要把官方插件包在自己里面。

### 装之前该知道的三个坑

1. **弹窗照旧会打断你。** 如果你指望 Parley 让自动审查不再问你，它做不到。只有把审批策略切成 `never` 才会没有弹窗，而那同时也剥夺了你的否决权。
2. **你批准之后就看不到反对意见了。** 当你放行一个被审查者拒绝的调用，模型收到的是普通成功结果，永远不会知道审查者曾经反对。Parley 目前不会补这条告警。
3. **审查者自身失败不在范围内。** 超时或输出不合规会让调用以 `AUTO_REVIEW_FAILED` 失败，并附带技术原因；这条路径 Parley 不处理。

状态行属于运行时上下文快照，Harness 只在快照变化时注入，不是每轮重复；它会在会话切到 `auto` 时出现。

## 刻意不做的事

- **从不授予任何权限。** 申诉结论为 `DECISION: ALLOWABLE` 也只是对未来调用的建议；模型必须自己重新发起，届时完整重审。
- **从不重放被拒调用。** 没有自动重试。
- **从不改写审查决定。** 被增强的只是既有拒绝面向模型的文本。
- **从不改变审批弹窗。** 见「装上之后到底会发生什么」：弹窗照旧出现，文案不变。
- **不在自动审查之外生效。** 工具仅在会话预设为 `auto` 时出现；其它预设下状态行与理由透出均不输出。
- **不为每次拒绝额外增加审查请求。** 只有显式调用 `auto_review_dialog` 才多花一次。

## 安装

profile 需已安装 `@deepseek-ai/dsh-experimental-auto-review`，且会话使用「自动审查」预设。

```sh
# 从 GitHub
dsh plugin --profile web add github:Cyclotrimethylenetrinitramine054/Parley

# 或从本地目录
dsh plugin --profile web add /绝对路径/dsh-auto-review-dialog
```

也可以用 **插件 → 添加插件** 选择包目录，页面提示需要时重启。

## 使用

1. 把会话切到自动审查（`/permission auto` 或权限选择器）。
2. 下一次运行时上下文快照会带上 `Auto review is active for this session…` 段落。
3. 你拒绝一个被审查者拒绝的调用时（或审批策略为 `never` 时），其结果末尾附上审查者的理由原文。
4. 理由不清楚时，调用 `auto_review_dialog`：

```
auto_review_dialog({
  message: "这个调用是哪部分导致拒绝？需要怎样调整才可能被接受？",
  tool_name: "pwsh"                 // 可选，默认取最近一次拒绝
})
```

回答以 `DECISION: ALLOWABLE` 或 `DECISION: STILL_DENIED` 结尾。

## 成本

- 状态行属于运行时上下文快照，DeepSeek Harness 只在快照变化时注入，不是每轮重复。
- 拒绝本身不产生额外开销：理由本就在持久化结果的详情里。
- 一次申诉产生一次审查请求（外加申诉工具调用自身那一次常规审查）。

## 验证状态

- 状态行：已在实机会话的运行时上下文中观察到。
- 申诉对话：实机验证，含多轮上下文延续与 3 轮上限。
- 拒绝理由透出：用真实模块 + mock Cordis 上下文做离线验证（七项：仅在 auto 输出、理由原文透传、无理由兜底、审批审计回溯、无关拒绝不误判、非 auto 不改写、工具可见性门控）。开发期间没有真实产生过一次 `AUTO_REVIEW_DENIED` 端到端。

## 兼容性

针对 `@deepseek-ai/dsh-experimental-auto-review` 0.2.2-rc.5 与 DeepSeek Harness 0.2.2-rc.5 编写。只依赖稳定面：`systemPrompt.context()`、`tools/post-execute` waterfall、`tools.register({ when })`、`permissionPresets.current()`，以及会话审计事件 `tool/result` 与 `approval/asked`。

申诉对话使用的审查策略文本是官方策略的逐字副本，以保证理由口径一致。若未来 Harness 改动该策略，这份副本需要同步。

## 与其他插件的关系

社区里的 `dsh-auto-review`、`dsh-agent-approval`、`dsh-smart-approval` 等项目各自实现审查引擎，替换或绕开官方审查者。本插件方向相反：它假定官方审查者存在，只在其之上增加可见性与追问通道。

## 它是怎么造出来的

Parley 由一位人类操作者与一个 AI 编码代理协作完成——DeepSeek Harness 的根代理 `lead`，运行 `deepseek-v4.1-flash`。

- **决策由人做。** 每个分叉都由操作者拍板：选择旁挂增强而非替换审查引擎；选择运行时上下文行而非每次拒绝都提示；选择带上下文的 3 轮上限；以及"申诉不自动重试"这条规则。
- **实现是协作的。** 代理编写插件、离线验证套件、文档与图标，随后把 bundle 装入实际 profile，并在真实会话中运行验证。
- **结论是核对过的，不是假设的。** 文中每一条行为描述都对照运行中的 Harness 或已安装模块验证过；未覆盖的部分列在「验证状态」里，包括只做了离线验证的那条路径。

除特别注明外，本仓库的代码与文字由 AI 生成。欢迎指正、审查与提交补丁。

## 许可证

MIT
