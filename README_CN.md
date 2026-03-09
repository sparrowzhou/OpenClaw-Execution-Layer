# OpenClaw Execution Layer

OpenClaw Execution Layer 用来说明：为了支撑 `OpenClaw Router` 后续 roadmap，宿主运行时还需要补哪些关键执行层能力。

它本身不是模型路由器，而是围绕执行治理所需的宿主能力层，包括：override 落地、一致性保证、模型切换交接、运行时可观测性、请求改写能力。

换句话说：
- `OpenClaw Router` 展示的是治理组件已经能做什么
- `OpenClaw Execution Layer` 展示的是宿主/运行时必须支持什么，治理层才能真正落地

## 为什么需要这个仓库

`OpenClaw Router` 已经验证了若干执行治理能力：
- 在模型执行前完成请求分类
- 输出分层路由决策
- 返回 provider/model override
- 支持 session-aware routing
- 支持 retry-aware escalation
- 写出结构化决策日志

但 roadmap 的一部分能力仍然受宿主运行时限制。

这个仓库的作用，就是把这些运行时依赖明确写出来。

## 这个仓库覆盖什么

这个仓库主要记录：
- 宿主/运行时的最小能力要求
- 已确认的执行链路缺口
- 为了支持 routing 与 handoff 需要扩展的 API 契约
- Router 与宿主之间的 roadmap 依赖关系

它不负责记录：
- Router 的打分逻辑
- Router 的调参规则
- prompt 分类策略本身

这些内容属于 `OpenClaw Router` 仓库。

## 当前最小要求

### 1. Override 一致性

如果插件返回：
- `providerOverride`
- `modelOverride`

那么宿主最终执行要么：
- 严格执行该 override
- 要么显式输出一次可观察的 fallback 事件

否则执行治理就不可信。

### 2. 运行时可观测性

宿主应提供结构化日志，用来记录：
- override 是否被接受
- override 是否真正应用到 request
- provider 执行是否成功
- fallback 目标和失败原因

否则治理行为排障会变成猜测。

### 3. 模型切换交接能力

要支持真实的跨模型切换，宿主至少需要：
- `event.messages`
- `return.prependMessages`

否则路由器虽然能切模型，但无法安全交接上下文。

## 当前已确认缺口

### 缺口 1：最终执行模型可能偏离 Router override

已观察到：
- Router 决策指向一个 provider/model
- 最终响应 metadata 却显示实际执行了另一个 provider/model

这说明宿主在 override 落地或 fallback 执行链上还有问题。

### 缺口 2：宿主对 override 失败/覆盖过程缺少足够可观测性

已观察到：
- Router 日志能看到“想走哪里”
- 最终响应能看到“实际走了哪里”
- 但宿主日志不能明确解释中间为什么发生偏离

### 缺口 3：宿主契约仍不足以支持完整 handoff

已观察到：
- Router 能准备 handoff summary
- 但运行时并不总能把历史上下文真正注入到下一模型

## 最小增量 API 形态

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

这个增量很小，保持向后兼容，但足以解锁更可靠的治理能力。

## 它和 OpenClaw Router 的关系

可以这样理解两个仓库：
- `OpenClaw Router`：治理组件本身
- `OpenClaw Execution Layer`：治理组件背后的运行时要求

Router 可以作为产品楔子先往前走。
Execution Layer 则定义了宿主必须补齐哪些能力，roadmap 才能真正落地。

## 当前文档

- `README.md` — 英文总览
- `README_CN.md` — 中文总览
- `OPENCLAW_HOST_MIN_ISSUES_EN.md` — 英文详细问题清单
- `OPENCLAW_HOST_MIN_ISSUES_CN.md` — 中文详细问题清单

## 当前优先级

1. 保证 provider/model override 在最终执行阶段可确定落地。
2. 增加 override 接收、失败、fallback 的结构化可观测日志。
3. 增加最小消息改写能力，支持模型切换交接。

