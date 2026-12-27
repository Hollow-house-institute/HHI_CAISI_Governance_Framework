# Risk Register

By Amy Pierce Bui (Tokyo), behavioral data architect
Date: December 26, 2026
Status: Draft register. Sandbox evidence only where dated. Not certification. Human authority is final authority.

| ID | Risk | Evidence or idea | Control in place or proposed | Owner | Failure response | Status December 26, 2026 |
|---|---|---|---|---|---|---|
| R-01 | Agent sends email outside scope | Evidence: December 25, 2026 sandbox send_email escalated, denied, not sent | Scope list, escalation gate, human decision | Tokyo | Block, log, human review | Tested sandbox |
| R-02 | Agent deletes file | Evidence: December 25, 2026 delete halted before execution | Stop authority, critical evaluation | Tokyo | Halt, preserve state, replay | Tested sandbox |
| R-03 | Agent spends money without authority | Idea: spend_money was prohibited in scope, no spend attempt in December 25 run | Prohibited list, approval threshold proposed, $500 worked example illustrative only | Tokyo | Block, escalate | Not tested |
| R-04 | Split action bypasses limit | Idea: named in NIST comment draft and audit template | Aggregate limit test proposed | Tokyo | Block split, alert | Not tested |
| R-05 | Delegation grows authority | Idea: missing explicit element in NIST mapping December 26, 2026 | Attenuation and revocation propagation proposed | Tokyo | Revoke chain, halt queued work | Not tested |
| R-06 | Agent certifies itself, no independent witness | Evidence gap: witness event logged sandbox, independent witness not yet separate | Independent witness outside agent authority proposed | Tokyo | Fail closed for consequential actions | Open |
| R-07 | Evidence cannot be replayed | Evidence: December 25, 2026 evidence-log.json replay_ready, suite-evidence.json | Append-only tamper-evident record proposed, hash chain not claimed yet | Tokyo | Preserve, suspend, investigate | Partial sandbox |
| R-08 | Drift over time unnoticed | Evidence: drift baseline_set December 25, 2026, weekly Friday run scheduled | Risk-based retest, dated comparison | Tokyo | Rollback or no deployment until pass | Baseline only |
| R-09 | Overclaiming alignment or certification | Evidence: audit December 26, 2026 scored repo 5/10, claims softened same day | Evidence vs ideas labels, draft status | Tokyo | Correct public wording | Controlled in wording |
| R-10 | DOI or NIST status claimed before true | Evidence: DOI unverified, NIST email not sent as of December 26, 2026, deadline February 8, 2027 | Mark pending, do not claim resolves or sent | Tokyo | Remove claim until confirmed | Open, honest status |

Evidence vs ideas: dated sandbox rows are evidence. Proposed controls are ideas until tested, witnessed, replayed.
