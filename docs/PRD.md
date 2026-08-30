# Product requirements

## Outcome

Reduce safely recoverable after-hours AMR downtime at one pilot site while reducing unnecessary engineer wake-ups.

## MVP requirements

- Receive, authenticate, normalize, deduplicate, and timestamp vendor events.
- Route incidents into acknowledged, investigating, monitoring, resolved, or escalated states.
- Display tenant-scoped robot context and the current approved runbook version.
- Block any command outside the customer allowlist or operator certification.
- Record every view, decision, command, result, and notification in an append-only audit stream.
- Escalate with robot, event, attempted steps, evidence, and a verified delivery receipt.
- Report response time, recovery time, recovered minutes, repeat events, and blocked unsafe actions.

## Acceptance criteria

- Duplicate webhooks create one actionable incident.
- A stale or malformed event cannot trigger an action.
- An unknown command result is never reported as success.
- Cross-tenant access tests fail closed.
- Connector loss is visible within two heartbeat intervals.
- Every resolved incident references a runbook version and operator identity.
- Console supports keyboard operation and explicit loading, empty, error, degraded, and stale states.

## Non-goals

Autonomous robot operation, predictive maintenance, industrial-arm support, physical repairs, and safety-controller bypass.

