# OpenClaw Host Minimal Issue List

## Purpose

This note is intended for filing host-side OpenClaw issues or planning a direct fix in the host runtime.

The `OpenClaw Router` plugin is already able to:

- classify requests in `before_model_resolve`
- return `providerOverride` / `modelOverride`
- persist structured routing decisions

However, the host does not consistently honor the plugin's returned model override on every execution path.

## Key Conclusion

The current minimal host issue is not incorrect Router classification. The problem is that **OpenClaw does not consistently carry `providerOverride` / `modelOverride` through to the final execution model**.

Confirmed behavior:

- simple requests: Router decision matches final execution
- code requests: Router decision matches final execution
- complex analysis requests: Router decision does not match final execution

That points to a host-side override application or fallback issue, not total plugin failure.

---

## Issue 1: Final execution model diverges from Router override on complex requests

### Symptom

After standardizing test agents onto the same baseline default model, the Router decision log for a complex prompt clearly shows:

- `selectedProvider = claude-cli`
- `selectedModel = sonnet-4.5`

But the final response metadata reports:

- `provider = codex-cli`
- `model = gpt-5.3-codex`

In other words:

- plugin decision: `claude-cli/sonnet-4.5`
- actual execution: `codex-cli/gpt-5.3-codex`

This is not a classification miss. The host execution path is not strictly honoring the plugin override.

### Reproduction

1. Install and enable the `OpenClaw Router` plugin.
2. Standardize test agents onto the same baseline model, for example:
   - `lawyer-assistant -> lmstudio/qwen3.5-35b-a3b`
   - `immigration-lawyer -> lmstudio/qwen3.5-35b-a3b`
   - `immigration-officer -> lmstudio/qwen3.5-35b-a3b`
3. Configure Router tiers:
   - `efficient-response -> lmstudio/qwen3.5-35b-a3b`
   - `cost-optimized-solving -> claude-cli/sonnet-4.5`
   - `custom-policy -> claude-cli/opus-4.6`
   - `control-orchestration -> claude-cli/opus-4.6`
   - `assured-intelligence -> codex-cli/gpt-5.3-codex`
4. Send a complex prompt such as:

```text
analyze the tradeoffs between monolith and microservices for a team of 10 engineers, focusing on risk, migration cost, and operational complexity
```

5. Inspect both:
   - Router decision log
   - final response `agentMeta.provider/model`

### Actual Result

Router decision log shows:

- `agentId = immigration-lawyer`
- `originalTier = cost-optimized-solving`
- `selectedProvider = claude-cli`
- `selectedModel = sonnet-4.5`
- `overrideApplied = true`

Final response shows:

- `agentMeta.provider = codex-cli`
- `agentMeta.model = gpt-5.3-codex`

### Expected Result

If the plugin returns:

- `providerOverride = claude-cli`
- `modelOverride = sonnet-4.5`

then the final execution model should match it, unless the host emits an explicit observable fallback event.

### Suspected Areas

Check, in order:

- the bridge between `before_model_resolve` return values and the actual request builder
- whether agent default model resolution runs again after hook application
- whether provider failure fallback silently rewrites the final model
- whether CLI provider failure paths skip structured error/fallback logging

### Suggested Fix

- Give `providerOverride` / `modelOverride` a clear priority at final request assembly time
- If override execution fails, log:
  - requested override target
  - failure reason
  - fallback provider/model
- Expose whether the final execution model came from plugin override in response metadata

---

## Issue 2: Missing host observability when override is ignored, replaced, or fails

### Symptom

Current logs show Router decisions, including:

- chosen tier
- chosen provider/model

But if final execution does not follow that override, the host does not explicitly report:

- whether the override was accepted
- whether it was later overwritten
- whether provider execution failed
- whether fallback happened
- why fallback happened

This forces debugging through side-by-side comparison of Router logs and final `agentMeta`, instead of host-native observability.

### Reproduction

Use the same steps as Issue 1.

### Actual Result

Visible today:

- Router decision logs
- final response `agentMeta`

Not visible:

- override acceptance confirmation
- override replacement reason
- provider execution failure reason
- fallback decision details

### Expected Result

The host should emit at least one structured log entry like:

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

### Suspected Areas

- provider selection and fallback branches in the host request executor
- response metadata generation
- missing observability between hook consumption and provider dispatch

### Suggested Fix

- add structured host logs at hook application time
- force logging of provider execution failures
- force logging of fallback target selection
- correlate those logs with `runId` / `sessionId`

---

## Issue 3: Host API cannot support real model-handoff context transfer yet

### Symptom

Router already supports:

- session stickiness
- strong-upgrade switching
- retry-based escalation
- handoff summary preparation

But during a model switch, the plugin cannot actually inject the prior context into the next model. That is not a Router gap. The current host API only exposes:

- `event.prompt`
- `providerOverride/modelOverride`

The host does not expose:

- full `messages/history` read access
- `prependMessages` / `messagesOverride` style request mutation

### Actual Result

On switch, the plugin can only:

- log `handoffContextPreview`
- log `handoffDeliveryStatus = unsupported`

It cannot deliver real handoff context to the next model.

### Expected Result

The host should extend `before_model_resolve` with minimal support for:

- `event.messages`
- `return.prependMessages`

That is enough for plugins to inject a handoff summary during model switches.

### Suspected Areas

- host plugin event type definitions
- request builder lacking message-level mutation support
- final model request stage only consuming model override, not context mutation

### Suggested Fix

Minimal additive design:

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

This stays backward-compatible while enabling Router and similar governance plugins to perform minimal viable handoff.

---

## Recommended Minimal Fix Order

1. Fix host-side consistency for `providerOverride/modelOverride`.
2. Add structured host logs for override acceptance, replacement, failure, and fallback.
3. Extend `before_model_resolve` with `messages` + `prependMessages` to support real handoff.

---

## One-Line Issue Summary

OpenClaw plugins can currently return model overrides, but the host does not consistently apply them across all execution paths, does not expose explicit override/failure/fallback observability, and does not yet provide message-level request mutation needed for real cross-model handoff.
