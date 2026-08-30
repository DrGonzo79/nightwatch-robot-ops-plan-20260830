# Implementation handoff

Build only after validation gates pass. Begin with vertical slices: (1) signed event → deduped incident → audit entry; (2) acknowledgement → runbook retrieval → escalation receipt; (3) approved command → verified robot state → report. Use a typed vendor adapter, explicit incident state machine, tenant-scoped authorization, idempotency keys, and OpenTelemetry traces. Write tests first for malformed/stale events, duplicate delivery, tenant isolation, denied commands, ambiguous vendor results, and notification fallback.

