## 2026-08-03 - Temporal snapshot caller context precedence

**Learning:** PostgreSQL temporal snapshot errors feed both caller classification and snapshot outcome telemetry, so an already-failed caller context must take precedence when the returned database error reports a different cancellation type.

**Action:** In `temporalSnapshotError`, classify `ctx.Err()` before the returned error while preserving the bounded operation message and established conflict/not-found sentinels.

## 2026-08-10 - Bedrock extraction context identity

**Learning:** Bedrock extraction may retry a provider-returned deadline while the caller context remains live, but its terminal bounded error must still preserve recognized cancellation and deadline sentinels after retries stop.

**Action:** Keep `context.Canceled` and `context.DeadlineExceeded` discoverable through the final Bedrock invocation error without changing retry decisions, telemetry outcomes, or bounded provider text.
