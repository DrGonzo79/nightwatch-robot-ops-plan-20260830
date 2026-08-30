# Nightwatch — after-hours exception response for warehouse robots

Nightwatch is a managed operations service that watches one narrow class of autonomous mobile robots (AMRs) after hours, triages exceptions, safely performs approved remote recoveries, and escalates physical interventions to the customer's on-call team. The initial customer is a US third-party logistics (3PL) warehouse running 20–100 AMRs on a second or third shift without enough robotics specialists onsite.

The premise comes from Ideabrowser's public idea, [“The call center for robots”](https://www.ideabrowser.com/hub/ideas/the-call-center-for-robots-760215d4), published August 30, 2026. The newsletter cites 542,000 industrial robots installed in 2024 and 4.6 million operating globally. Those figures are market context, not proof of demand; the plan starts with paid manual pilots.

## The painful job

When an AMR becomes blocked, loses localization, faults at a charger, or repeatedly fails a task overnight, a shift supervisor currently checks several dashboards, calls an off-duty automation engineer, or leaves the robot idle. The outcome is missed picks, slower dock turns, overtime, and an expensive specialist dragged into low-level triage.

Nightwatch's narrow promise: **“For one AMR fleet and one site, we acknowledge every approved after-hours exception in under 60 seconds and either restore service safely or escalate with a complete evidence packet.”** It is not autonomous robot control, predictive maintenance, or a multi-vendor robotics platform.

## ICP and JTBD

- **Buyer:** VP/Director of Operations at a 3PL with 1–5 sites and measurable overnight throughput commitments.
- **Daily champion:** warehouse automation manager who owns uptime but cannot staff a 24/7 robotics desk.
- **User:** shift supervisor who needs a single accountable responder.
- **JTBD:** “When robots stall after my automation team goes home, restore safe flow quickly without waking a senior engineer for every routine fault.”
- **Disqualifiers:** safety-critical industrial arms, sites without vendor-approved remote actions, fleets under 10 robots, or customers unwilling to provide incident logs.

## Paid wedge and offer ladder

| Offer | Scope | Price hypothesis |
|---|---|---:|
| Readiness audit | Incident replay, SOP map, access/safety review | $2,500 one-time |
| Nightwatch Pilot | One site, one AMR vendor, nights/weekends, human operators | $6,000/month + $3,000 setup |
| Managed Desk | 24/7 coverage, response SLA, monthly reliability review | $12,000–$20,000/month/site |
| Fleet Intelligence | Cross-site patterns and vendor scorecards after enough data exists | custom, later |

Pilot capacity should be capped. Never promise outcome-based uptime until baseline incident volume and recovery permissions are known.

## MVP workflow

1. Customer connector or forwarding rule sends a normalized robot exception.
2. Rules classify the event; unknown, stale, or safety-sensitive events are blocked from remote action.
3. Operator sees robot context, camera links if approved, recent events, and the customer-approved runbook.
4. Operator acknowledges, runs a permitted recovery step, or escalates.
5. Every command requires identity, reason, runbook version, and an immutable audit event.
6. Shift supervisor receives a concise resolution; the morning report shows downtime avoided and recurring causes.

## Sample dashboard

**Acme Fulfillment · Newark · 11:42 PM**

| Robot | Event | State | Age | Next action |
|---|---|---|---:|---|
| Locus-27 | Localization confidence low | Investigating | 00:38 | Compare map + camera |
| Locus-14 | Charger handshake timeout | Recovered | 03:12 | Monitor 10 min |
| Locus-08 | E-stop asserted | Escalated | 01:04 | Physical inspection required |

KPIs: median acknowledge time, median safe recovery time, recovery rate without onsite dispatch, robot-minutes restored, repeat incident rate, unsafe-command attempts blocked, and escalation packet completeness. “Tickets closed” is a vanity metric.

## Data model

- `organizations`, `sites`, `fleets`, `robots`
- `connectors` with vendor, credentials reference, health, and last heartbeat
- `incidents` with source event, severity, state, timestamps, and dedupe key
- `runbooks` and immutable `runbook_versions`
- `actions` with operator, authorization, command, result, and evidence
- `escalations`, `contacts`, and notification delivery receipts
- `shifts`, `operators`, `certifications`, and assignment history
- `metrics_rollups` for SLA and ROI reporting

Tenant isolation, least privilege, retention controls, encryption, and append-only audit records are mandatory from the first pilot.

## Architecture

```mermaid
flowchart LR
  V[AMR vendor webhook/API] --> I[Event gateway]
  I --> N[Normalizer + dedupe]
  N --> Q[Incident queue]
  Q --> C[Operator console]
  C --> P[Policy + runbook engine]
  P -->|approved| A[Vendor action adapter]
  P -->|blocked/escalate| E[Customer on-call]
  A --> L[(Audit log)]
  E --> L
  Q --> M[Metrics + alerts]
```

Start with a modular monolith: TypeScript/Next.js console and API, PostgreSQL, a durable queue, object storage for evidence, and an OpenTelemetry-compatible telemetry pipeline. Isolate vendor adapters behind a strict interface. Use idempotency keys for ingestion and commands; commands default to deny.

## AI/model strategy

AI may summarize long event histories, retrieve the correct approved runbook, cluster recurring fault text, and draft handoff notes. It must not independently execute robot commands in the MVP. Retrieval is restricted to tenant-scoped, versioned documents; every model output shows citations and confidence. Redact credentials and sensitive camera content before model use. Track hallucination rate, operator override rate, latency, cost per incident, and citation coverage. A deterministic fallback always remains available.

## Economics

At $6,000/month, a pilot with roughly $2,100 operator labor, $600 software/vendor costs, and $500 support allocation yields about 47% contribution margin before sales overhead. The path to 65%+ margin is shared coverage across low-correlated sites and fewer minutes per incident—not premature AI autonomy. The customer case works when avoided overnight specialist coverage, onsite dispatches, and robot downtime exceed the fee. Validate with actual incident exports and loaded labor/throughput costs.

## Validation before product

1. Find 50 job postings for “remote robot operator,” “AMR support,” and warehouse automation night coverage; record employer, vendor, hours, and salary as budget evidence.
2. Interview 15 automation managers; request anonymized incident logs, not opinions.
3. Shadow three night shifts without pitching. Measure alert-to-awareness, escalation paths, and idle minutes.
4. Sell two $2,500 readiness audits, then one prepaid 30-day pilot.
5. Kill or reposition if fewer than 3 of 15 prospects share logs, no one prepays, or recoverable incidents cannot support at least 5× monthly ROI.

## Moat

The moat is not the dashboard or an LLM. It can become the permission-aware library of verified recovery procedures, incident/outcome data across comparable fleets, operator certification, trusted integrations, and proof that response improves throughput without compromising safety. Vendor relationships and excellent auditability compound; generic “AI agents for robots” do not.

## 30/60/90 days

- **Days 1–30:** pick one AMR vendor; conduct interviews and observations; sell readiness audits; define safety boundary and baseline metrics.
- **Days 31–60:** run concierge coverage using customer tools; build only event intake, queue, audit log, and handoff; complete tabletop incident drills.
- **Days 61–90:** convert one pilot to recurring, add the first vendor adapter, publish an ROI review, and decide whether repeatability supports a second site.

## Build prompts

Copy/paste phased prompts are included in the [interactive companion](index.html). Supporting decisions live in [docs](docs/), and source implementation guidance in [src/README.md](src/README.md).

## Source

- Ideabrowser, [The call center for robots](https://www.ideabrowser.com/hub/ideas/the-call-center-for-robots-760215d4)
- International Federation of Robotics, [Global robot demand in factories doubles over 10 years](https://ifr.org/news/global-robot-demand-in-factories-doubles-over-10-years/1st/)
- TaskUs, [Saving dinner from last-mile robot delivery chaos](https://www.taskus.com/insights/saving-dinner-from-the-last-mile-robot-delivery-chaos/)

This independent build plan summarizes a public concept. It does not reproduce the paid/private newsletter.

