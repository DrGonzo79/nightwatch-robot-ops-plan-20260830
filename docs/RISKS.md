# Risks

| Risk | Mitigation | Kill signal |
|---|---|---|
| Safety incident or unauthorized command | deny-by-default policy, certification, audit, kill switch | vendor/customer cannot define safe remote actions |
| Vendor API restrictions | concierge first, written permission, adapter boundary | no reliable authorized access |
| Liability/insurance burden | counsel, clear responsibility matrix, appropriate coverage | economics fail after insurance/controls |
| Correlated incident spikes | staffing caps, admission control, overflow escalation | peak concurrency destroys SLA/margin |
| Weak demand | paid audits and prepaid pilots | <3/15 share logs or zero prepays |
| Low recoverability | incident replay before contract | most incidents require physical intervention |
| Model hallucination | advisory-only AI, citations, deterministic fallback | unsafe suggestion rate cannot be controlled |
| Customer concentration | site/vendor caps after repeatability | one account dominates revenue |
| Surveillance/privacy | minimize camera data, access logging, retention controls | required data exceeds acceptable policy |

