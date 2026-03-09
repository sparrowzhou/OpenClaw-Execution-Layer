# OpenClaw Execution Layer

OpenClaw Execution Layer describes the host-side runtime capabilities needed to support the roadmap behind OpenClaw Router.

It is not a model router by itself. It is the dependency layer around execution control: override application, model-handoff support, runtime observability, and request mutation capabilities.

In other words:
- `OpenClaw Router` shows what the governance component can already do
- `OpenClaw Execution Layer` shows what the host/runtime must support for that governance layer to fully work

## Why This Repository Exists

OpenClaw Router already demonstrates several execution-governance behaviors:
- request classification before model execution
- tier-based routing decisions
- provider and model override output
- session-aware routing behavior
- retry-aware escalation
- structured routing logs

But some parts of the roadmap are still constrained by the host runtime.

This repository exists to make those runtime requirements explicit.

## What This Repository Covers

This repository is for:
- minimum host/runtime requirements
- confirmed execution-path gaps
- API contract extensions needed for routing and handoff
- roadmap dependencies between the Router and the host runtime

This repository is not for:
- Router scoring logic
- Router tuning rules
- prompt-classification policy itself

Those belong in the `OpenClaw Router` repository.

## Current Minimal Requirements

### 1. Override Consistency

If a plugin returns:
- `providerOverride`
- `modelOverride`

then the final execution path must either:
- honor that override exactly, or
- emit an explicit observable fallback event

Without that guarantee, execution governance cannot be trusted.

### 2. Runtime Observability

The host should expose structured logs for:
- override accepted or rejected
- override applied to request or replaced later
- provider execution success or failure
- fallback target and failure reason

Without that, debugging governance behavior becomes guesswork.

### 3. Model Handoff Support

For real cross-model switching, the host needs minimal message-level support such as:
- `event.messages`
- `return.prependMessages`

Without this, a router can switch models but cannot safely transfer context.

## Current Confirmed Gaps

### Gap 1. Final execution model can diverge from Router override

Observed behavior:
- Router decision says one provider/model should run
- final response metadata shows a different provider/model actually ran

This indicates a host-side override application or fallback issue.

### Gap 2. The host does not expose enough observability around override failure or replacement

Observed behavior:
- Router logs show the intended route
- final response shows the actual route
- host logs do not clearly explain why they differ

### Gap 3. The host contract is still too narrow for full model handoff

Observed behavior:
- the router can prepare a handoff summary
- the runtime cannot always inject prior context into the next model

## Minimum Additive API Shape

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

This is small, backward-compatible, and enough to unlock more reliable governance behavior.

## Relationship To OpenClaw Router

A simple way to read the two repositories:

- `OpenClaw Router`: the governance component
- `OpenClaw Execution Layer`: the runtime requirements behind it

The Router can move faster as a product wedge.
The Execution Layer defines what the host must support for the roadmap to fully land.

Repository link: [OpenClaw Router](https://github.com/sparrowzhou/OpenClawRouter)

## Current Documents

- `README.md` — English overview
- `README_CN.md` — Chinese overview
- `OPENCLAW_HOST_MIN_ISSUES_EN.md` — detailed English issue list
- `OPENCLAW_HOST_MIN_ISSUES_CN.md` — detailed Chinese issue list

## Next Step Priorities

1. Make provider/model override deterministic at final execution time.
2. Add structured observability around override acceptance, failure, and fallback.
3. Add minimal message mutation support for model handoff.

