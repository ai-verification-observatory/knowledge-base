---
title: Red team
question: Can agents find what breaks a verification design, experiment or prototype before anyone relies on it?
status: open
area: methods
maturity: research
related: [threat-models, tamper-evidence]
tags: []
---

## Why it matters

A verification mechanism is only as good as the best attack anyone has tried on it. Teams test their own mechanisms against the cheating strategies they thought of. Agent-run red teaming can try more of them, on every commit, and record what held as well as what broke.

## Approaches

| Project | Approach | Status |
|---|---|---|
| [redteam](../projects/redteam.md) | Scoped engagements: agents restate the claim and threat model, rank candidate attacks by class, try them, and confirm every break with a reproduction | scaffold |

## What we know

No findings yet.

## Open questions

- [Agent attack coverage](../problems/agent-attack-coverage.md): Which attack classes do agents find well, and which do they miss? (empirical, medium priority)
- [Confirming agent-found breaks](../problems/agent-break-confirmation.md): Can an agent tell a real break from a plausible-sounding one without a human rerunning it? (empirical, medium priority)
- [Disclosure outside the organisation](../problems/external-disclosure.md): How should a break in a system outside the organisation be disclosed, and to whom? (policy, low priority)

## Sources

None yet.
