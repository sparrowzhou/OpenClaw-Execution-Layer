# OpenClaw 宿主侧最小问题清单

## 目的

这份清单用于给 OpenClaw 宿主侧提 Issue 或直接安排修复。当前 `OpenClaw Router` 插件已经能够：

- 在 `before_model_resolve` 阶段完成分类和模型选择
- 返回 `providerOverride` / `modelOverride`
- 写出完整决策日志

但在真实执行链中，宿主并没有在所有请求路径上稳定执行插件返回的模型 override。

## 关键结论

当前最小问题不是 Router 分类错误，而是 **OpenClaw 宿主没有稳定把插件返回的 `providerOverride` / `modelOverride` 落实到最终执行模型**。

已确认现象：

- 简单类请求：Router 决策与最终执行一致
- 代码类请求：Router 决策与最终执行一致
- 复杂类请求：Router 决策与最终执行不一致

这说明问题不是“插件完全失效”，而是“宿主某些执行路径会忽略、覆盖或回退插件 override”。

---

## 问题 1：复杂类请求中，宿主最终执行模型与 Router override 不一致

### 现象

在统一 agent 默认模型基线后，复杂类 prompt 的 Router 决策日志明确显示：

- `selectedModel = claude-cli/sonnet-4.5`
- `selectedProvider = claude-cli`

但最终请求返回的 `agentMeta` 却显示：

- `provider = codex-cli`
- `model = gpt-5.3-codex`

也就是说：

- 插件决策：`claude-cli/sonnet-4.5`
- 最终实际执行：`codex-cli/gpt-5.3-codex`

这不是分类误差，而是宿主执行链没有严格遵守插件 override。

### 复现步骤

1. 安装并启用 `OpenClaw Router` 插件。
2. 将测试 agent 的默认模型统一到同一个基线，例如：
   - `lawyer-assistant -> lmstudio/qwen3.5-35b-a3b`
   - `immigration-lawyer -> lmstudio/qwen3.5-35b-a3b`
   - `immigration-officer -> lmstudio/qwen3.5-35b-a3b`
3. 配置 Router tier：
   - `efficient-response -> lmstudio/qwen3.5-35b-a3b`
   - `cost-optimized-solving -> claude-cli/sonnet-4.5`
   - `custom-policy -> claude-cli/opus-4.6`
   - `control-orchestration -> claude-cli/opus-4.6`
   - `assured-intelligence -> codex-cli/gpt-5.3-codex`
4. 发送复杂类 prompt，例如：

```text
analyze the tradeoffs between monolith and microservices for a team of 10 engineers, focusing on risk, migration cost, and operational complexity
```

5. 同时检查：
   - Router 决策日志
   - 最终响应里的 `agentMeta.provider/model`

### 实际结果

Router 决策日志：

- `agentId = immigration-lawyer`
- `originalTier = cost-optimized-solving`
- `selectedProvider = claude-cli`
- `selectedModel = sonnet-4.5`
- `overrideApplied = true`

最终响应：

- `agentMeta.provider = codex-cli`
- `agentMeta.model = gpt-5.3-codex`

### 预期结果

如果插件返回：

- `providerOverride = claude-cli`
- `modelOverride = sonnet-4.5`

那么宿主最终执行模型应当与之保持一致，除非宿主显式记录了一次可观察的 fallback。

### 怀疑位置

优先排查：

- `before_model_resolve` hook 返回值与实际 request builder 的衔接处
- agent 默认模型解析逻辑是否在 hook 之后再次覆盖模型
- provider 失败后的 fallback 逻辑是否静默改写了最终模型
- CLI provider 调用失败时，是否没有把失败原因和 fallback 链显式打到日志里

### 建议修复

- 保证 `providerOverride` / `modelOverride` 在最终请求组装阶段拥有明确优先级
- 如果 override 失败，必须记录：
  - 原始 override 目标
  - 失败原因
  - fallback 到了哪个 provider/model
- 在最终响应 meta 中增加“最终执行模型是否来自插件 override”的可观察字段

---

## 问题 2：宿主缺少“override 被覆盖/失败”的显式可观测日志

### 现象

当前日志里可以看到 Router 决策，例如：

- Router 选择了什么 tier
- Router 打算走哪个 provider/model

但如果最终执行没有遵守这个 override，宿主没有明确输出：

- override 是否被接受
- override 是否在后续执行链被覆盖
- 是否发生 provider 调用失败
- 是否发生 fallback
- fallback 的原因和目标模型是什么

这导致排障时只能通过“Router 日志”和“最终 `agentMeta`”做侧面对比，宿主本身没有给出中间状态。

### 复现步骤

使用问题 1 的同一组步骤即可。

### 实际结果

只看到：

- Router 决策日志
- 最终响应 `agentMeta`

看不到：

- override 接收确认
- override 被覆盖的原因
- provider 执行失败的原因
- fallback 决策日志

### 预期结果

宿主至少应输出一条结构化日志，类似：

```json
{
  "source": "host-model-resolution",
  "requestedProviderOverride": "claude-cli",
  "requestedModelOverride": "sonnet-4.5",
  "overrideAccepted": true,
  "overrideAppliedToRequest": true,
  "providerExecutionSucceeded": false,
  "failureReason": "quota_exceeded",
  "fallbackProvider": "codex-cli",
  "fallbackModel": "gpt-5.3-codex"
}
```

### 怀疑位置

- 宿主请求执行器中的 provider 选择与 fallback 分支
- agent 执行完成后写 `agentMeta` 的地方
- hook 执行结果消费后的链路缺少 observability

### 建议修复

- 在 hook 生效点增加结构化宿主日志
- 在 provider 调用失败处强制记录错误原因
- 在 fallback 时强制记录 fallback 目标
- 把这部分日志与 `runId` / `sessionId` 关联起来

---

## 问题 3：当前宿主无法支持真正的模型切换交接（handoff）

### 现象

Router 已经支持：

- 会话锁模
- 强升级切换
- 连续 retry 升档
- handoff summary 准备

但切换模型时，插件无法把历史上下文真正注入给下一个模型。原因不是 Router 缺实现，而是宿主 API 只提供：

- `event.prompt`
- `providerOverride/modelOverride`

宿主没有提供：

- 完整 `messages/history` 读取
- `prependMessages` / `messagesOverride` 之类的请求改写能力

### 实际结果

现在切换时只能做到：

- 记录 `handoffContextPreview`
- 记录 `handoffDeliveryStatus = unsupported`

而不能让下一个模型真实拿到前文摘要。

### 预期结果

宿主应扩展 `before_model_resolve` 契约，最小支持：

- `event.messages`
- `return.prependMessages`

这样插件才能在模型切换时注入一段 handoff summary。

### 怀疑位置

- 宿主插件事件类型定义
- 请求组装器缺少消息级别改写能力
- 最终模型请求阶段只接受模型 override，不接受上下文 mutation

### 建议修复

最小增量设计：

```ts
type ChatMessage = {
  role: "system" | "user" | "assistant" | "tool";
  content: string;
  name?: string;
};

type BeforeModelResolveEvent = {
  prompt: string;
  messages?: ChatMessage[];
};

type BeforeModelResolveResult = {
  providerOverride?: string;
  modelOverride?: string;
  prependMessages?: ChatMessage[];
};
```

这样保持向后兼容，同时让 Router 和其他治理类插件拥有最小可用的 handoff 能力。

---

## 建议的最小修复优先级

1. 修复宿主对 `providerOverride/modelOverride` 的最终落地一致性。
2. 增加宿主侧结构化日志，明确 override 是否被覆盖、失败或 fallback。
3. 为 `before_model_resolve` 增加 `messages` + `prependMessages`，支持真正的模型切换交接。

---

## 对外提 Issue 时可用的一句话摘要

OpenClaw 当前插件 hook 已能返回模型 override，但宿主并未在所有请求路径上稳定执行该 override，且缺少 override 被覆盖/失败/fallback 的显式日志；同时宿主尚未提供消息级请求改写能力，导致模型切换时无法完成真正的上下文 handoff。
