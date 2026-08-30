# CEO review

**Mode:** Scope reduction. The broad call-center thesis was cut to one AMR vendor, one site, and approved after-hours exceptions.

## Alternatives considered

1. **Concierge desk (recommended):** small effort, medium operational risk. Uses customer consoles; proves demand quickly; weak software leverage initially.
2. **Integration-first SaaS:** large effort, high risk. Better scalability, but builds before permissions, workflows, and demand are known.
3. **Ideal multi-vendor network:** extra-large effort, high risk. Strong long-term data advantage, but vendor fragmentation and safety liability can kill it.

## Strongest challenges and decisions

- **Premise:** installed robots do not equal urgent support demand. Decision: gate build work behind paid audits, logs, and shadowed shifts.
- **Wedge/ICP:** “factories and warehouses” is too broad. Decision: start with US 3PL AMRs; explicitly exclude industrial arms.
- **GTM:** SEO landing pages alone will not reach operational buyers. Decision: mine job postings and integrator networks, then founder-led outbound with an incident-cost audit.
- **Economics:** fixed SLAs can destroy margin if incidents correlate. Decision: price pilots with volume bands, cap sites per operator, and measure concurrency before 24/7 promises.
- **Moat:** a dashboard and LLM are commodities. Decision: compound verified runbooks, authorization graphs, operator certification, and outcome data.
- **Architecture:** direct commands create unacceptable blast radius. Decision: deny-by-default policy engine, idempotency, immutable audit, per-tenant credentials, and an immediate kill switch.
- **Observability:** uptime alone hides unsafe behavior. Decision: monitor connector heartbeat, queue age, acknowledgement/recovery percentiles, blocked commands, escalation delivery, and audit completeness.

## Failure and rescue map

| Failure | Detection | Response | Customer sees |
|---|---|---|---|
| Connector heartbeat lost | missed heartbeat | page operator; switch to customer fallback channel | degraded-coverage banner |
| Duplicate/stale event | dedupe key/timestamp | suppress action; retain audit | incident marked duplicate/stale |
| Vendor API timeout | bounded timeout | no blind retry of commands; verify state first | “state unknown—escalated” |
| Unauthorized action | policy denial | block and audit | reason + escalation path |
| Notification failure | missing delivery receipt | retry alternate approved channel | visible delivery status |
| Model unavailable/wrong | timeout, citation/quality checks | deterministic runbook search | AI assistance unavailable |

## Eleven-section audit

1. **Architecture:** modular monolith is sufficient; isolate adapters and command path.
2. **Errors:** named above; never convert an unknown command result into success.
3. **Security:** tenant isolation, short-lived credentials, RBAC, command allowlists, camera-data minimization, audit export.
4. **Data flow:** nil/empty/malformed/stale inputs quarantine; upstream errors create visible degraded states.
5. **Code quality:** typed adapter contract and explicit incident state machine; avoid generic automation framework.
6. **Tests:** event fixtures, idempotency, policy denials, command ambiguity, notification fallback, tenant isolation, load drills.
7. **Observability:** SLO dashboard, paging for queue age/connector health, daily audit-gap report, runbooks.
8. **Database:** unique tenant-scoped dedupe keys; immutable action events; indexed open incidents and connector health.
9. **API:** versioned webhook schemas, signed requests, rate limits, idempotency headers, explicit command results.
10. **Scale:** correlated facility outages overwhelm shared staffing first; admission control and overflow escalation are mandatory.
11. **UX:** show safety state first; include empty/loading/error/stale states, keyboard workflow, contrast, and accessible alerts.

## Accepted / deferred / excluded

- **Accepted:** concierge pilot, event queue, policy/runbook console, audit trail, escalation, reporting.
- **Deferred:** predictive maintenance, multi-vendor normalization, automated billing, customer self-service.
- **Excluded:** autonomous command execution, industrial arms, hardware repair, safety-system overrides.

**Status:** DONE_WITH_CONCERNS — demand and vendor access remain unproven; the plan contains explicit validation gates.

