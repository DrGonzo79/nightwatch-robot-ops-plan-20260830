# Architecture

Use a TypeScript modular monolith for the pilot: Next.js console/API, PostgreSQL, durable job queue, object storage, and OpenTelemetry. Separate modules cover identity/tenancy, ingestion, incidents, runbooks/policy, vendor actions, notifications, audit, and reporting.

## Incident state machine

```mermaid
stateDiagram-v2
  [*] --> Received
  Received --> Quarantined: invalid/stale
  Received --> Open: valid + deduped
  Open --> Investigating: acknowledged
  Investigating --> Monitoring: approved recovery sent
  Investigating --> Escalated: blocked/physical action
  Monitoring --> Resolved: state verified
  Monitoring --> Escalated: timeout/unknown state
  Resolved --> [*]
  Escalated --> [*]
```

## Safety and security

Signed ingestion, per-tenant secret references, least-privilege vendor accounts, RBAC, operator certification, command allowlists, two-person approval for high-impact commands, immutable audit, retention controls, and a global/customer kill switch. A command timeout requires state verification before any retry.

## SLOs and alerts

- 99.9% incident ingestion availability during contracted coverage.
- p95 acknowledgement under 60 seconds for valid events.
- Alert on connector heartbeat loss, queue age over 30 seconds, notification delivery failure, command result ambiguity, blocked-command spikes, or missing audit fields.
- Runbooks for vendor outage, queue backlog, compromised credential, tenant-boundary alert, and staffing overflow.

