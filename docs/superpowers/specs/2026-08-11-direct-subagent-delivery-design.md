# Opt-In Direct Subagent Delivery Design

## Objective

Allow trusted subagent tasks to deliver an explicitly user-ready response directly to the originating channel without reopening the requester model session. Preserve the current orchestrated announcement behavior as the default, retain parent-session continuity, and keep compaction available outside the latency-sensitive delivery path.

## Problem

OpenClaw currently treats every subagent result as intermediate work. A completion is injected into the requester session, which may invoke the parent model repeatedly, trigger context compaction, and rewrite a response that the child already prepared and verified. In the observed nutrition workflow, canonical persistence finished after about 100 seconds, but requester continuation and compaction delayed Telegram delivery by another 106 seconds and made four model calls.

The default remains appropriate for arbitrary subagents because their output may contain internal details, require synthesis, or represent partial work. OpenClaw needs an explicit contract for the narrower case where a child produces a complete, safe, user-facing result.

## Completion Modes

Subagent spawning supports three conceptual completion modes:

- `orchestrated` (default): preserve current behavior. The child result becomes a requester-session completion event and the parent model decides what to send.
- `direct`: deliver a validated `userResponse` directly to the originating channel, then append a compact completion receipt to the requester transcript without running the requester model.
- `aggregate`: preserve current multi-child behavior. The requester waits for all required completions and synthesizes them.

This change implements the first two modes explicitly. Existing multi-child completion behavior remains the aggregate path and is not otherwise redesigned.

## Spawn Contract

Add an opt-in completion-delivery setting to the subagent spawn API. The public structured input is:

```json
{
  "completionDelivery": "direct"
}
```

Omitting the field is equivalent to `"orchestrated"`. The setting is stored with the subagent run so restart recovery and delayed completion use the same policy.

Direct delivery is available to any agent but must be selected per spawn. A per-agent global allowlist is not used because trust and response readiness vary by task.

## Child Result Contract

A directly deliverable child returns a structured final result:

```json
{
  "userResponse": "Logged lunch and verified today’s totals.",
  "details": {
    "status": "success"
  }
}
```

Only `userResponse` is eligible for channel delivery. `details`, tool traces, reasoning, internal events, file paths, and raw child transcript content are never forwarded automatically.

For a direct-mode spawn, the child system prompt requires the final assistant message to be exactly one JSON object matching this envelope: no Markdown fence, prefix, suffix, or second top-level value. The runtime parses the whole frozen final assistant message with a strict schema (`userResponse` is a string; `details` is optional JSON data; unknown top-level fields are rejected). It never searches ordinary prose for JSON fragments. A parse or schema failure takes the orchestrated path. Existing plain-text child results therefore remain valid and orchestrated.

## Direct-Delivery Qualification

Direct delivery occurs only when all conditions hold:

- The spawn explicitly requested `completionDelivery: "direct"`.
- The child run completed successfully.
- The originating delivery context resolves to a supported channel target.
- The structured result contains a nonempty `userResponse` within existing channel and message-size limits.
- The response is not `NO_REPLY`, an announce-skip token, or another internal control value.
- The run is the only registered completion-producing child for its requester run/turn; a second sibling makes every sibling in that group aggregate through orchestration.
- The delivery idempotency key has not already succeeded.

If any condition fails, OpenClaw uses the existing orchestrated announcement path. Direct mode never converts a failed, timed-out, empty, or malformed child result into user-visible success.

## Delivery and Idempotency

Reuse the existing direct announcement delivery infrastructure and the stable child-run announcement idempotency key. Direct delivery records the platform delivery result before considering the announcement complete. Retries after restart must resolve to the prior delivery rather than send a duplicate.

The direct path sends `userResponse` without a model call. It still applies existing channel formatting, chunking, target resolution, delivery policy, and transport error handling.

Before transport accepts any chunk, a definitive target, policy, or validation rejection may fall back to the existing requester queue. Once transport accepts a chunk or returns an indeterminate result, the runtime retains the completion as retryable under the same idempotency key and does not reopen the parent. It must never both send directly and reopen the parent for the same completed announcement.

## Parent Continuity Without Inference

After successful channel delivery, append two non-model artifacts to the requester session:

1. A delivery mirror containing exactly the delivered `userResponse`.
2. A compact structured completion receipt containing child session/run identity, task label, success status, direct-delivery mode, delivery timestamp, and a hash/identifier for the delivered response.

Do not inject the full child transcript or `details` into the requester conversation. The receipt tells future parent turns that the task completed and was delivered while keeping specialist working context isolated.

Writing these artifacts must not invoke the requester model. The parent can compact normally on a later genuine turn or through existing background maintenance. Direct delivery bypasses synchronous compaction, not compaction as a capability.

## Multi-Child and Nested Behavior

- Direct delivery is rejected when more than one completion-producing child is registered for the same requester run/turn, even if only one sibling requested direct mode. All sibling results then use the existing aggregate/orchestrated path.
- Nested subagents report to their immediate requester using existing internal completion semantics unless the final user-facing spawn explicitly requested direct delivery and resolves to the original external channel.
- A child with pending descendants is not directly delivered until its own run is settled and its structured result is final.
- Existing loop guards, descendant wake behavior, completion queues, and cleanup rules remain in force.

## Security and Privacy

- Direct delivery is opt-in and disabled by default.
- Only the explicit `userResponse` field crosses the trust boundary.
- Internal metadata is represented in a compact receipt, not user-visible text.
- Existing channel authorization and conversation-origin checks remain authoritative.
- External content, secrets, absolute paths, tool traces, and structured `details` are not automatically forwarded.
- The implementation logs mode, qualification/fallback reason, delivery duration, and model-call occurrence without recording response text.

## Observability

Add structured events for:

- Requested completion-delivery mode.
- Direct-delivery qualification result and fallback reason.
- Direct delivery attempted/succeeded/failed.
- Whether the requester model was invoked after child completion.
- Time from child completion to channel delivery.

These events enable a regression check that a successful direct completion performs zero requester-model calls.

## Compatibility

- Existing callers that omit the new field retain current behavior.
- Existing subagent result text remains valid and orchestrated.
- Existing completion-message, cron, nested-subagent, and multi-child flows retain their current behavior unless they explicitly opt in and qualify.
- Persisted runs created before this feature default to `orchestrated` during recovery.

## Testing

Unit and integration tests cover:

- Spawn schema parsing and persistence of both modes.
- Default orchestration unchanged.
- Successful direct `userResponse` delivered once with zero requester-model calls.
- Parent delivery mirror and compact receipt appended without full child details.
- Restart/retry idempotency with no duplicate channel send.
- Empty, malformed, silent, failed, timed-out, or oversized results falling back safely.
- Direct transport failure and retry behavior.
- Multiple-child aggregation staying orchestrated.
- Nested children and pending descendants staying internal until final settlement.
- Existing subagent announcement regression suites.
- A Telegram-style nutrition completion benchmark proving direct delivery avoids requester compaction and materially reduces completion-to-delivery latency.

## Rollout

Ship the capability disabled by default. Enable `completionDelivery: "direct"` first for the nutrition delegation that returns a verified structured result. Then opt in other self-contained specialist tasks such as server health/restart reports and single coding-task completion reports. Keep multi-agent synthesis, approvals, failures, and ambiguous tasks orchestrated.

## Success Criteria

- Successful opted-in completions reach the originating channel without a requester-model call.
- The requester transcript records delivery and completion continuity without importing child working context.
- Existing non-opted-in and aggregation flows are behaviorally unchanged.
- Delivery retries do not duplicate messages.
- Invalid or unsafe direct results fall back rather than disappear or leak internal content.
- The observed nutrition completion-to-delivery overhead drops from roughly 106 seconds to transport-level latency under normal local load.
