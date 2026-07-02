# ServeFlow — AI Scheduling Engine Design

## 1. Framing

Scheduling a service is a **constrained assignment problem**: given a set of `ServiceRole` slots (each with min/max headcount) and a pool of eligible `VolunteerProfile`s, assign volunteers to slots such that all hard constraints hold and the sum of soft-constraint scores is maximized. This is solved deterministically (no LLM in the assignment loop itself) so results are reproducible and explainable; an LLM is used only in the separate AI Assistant for natural-language Q&A over the results, and optionally to phrase the human-readable summary of a run.

This is a variant of generalized assignment / bipartite matching with side constraints — solvable well by a weighted bipartite matching (Hungarian-algorithm style) for the common case, falling back to a constraint solver (e.g. OR-Tools CP-SAT via a Node binding, or a hand-rolled greedy-with-backtracking for v1) when dependencies span multiple roles (e.g. "don't assign the same two people to both Camera 2 and Streaming this week if they were paired last week too," which is a workload-diversity soft constraint, not per-slot).

## 2. Hard Constraints (must hold — a volunteer who fails one is not a candidate for that slot)

1. **Availability:** volunteer's `Availability` for the service date is `AVAILABLE` (or `MAYBE` only if explicitly allowed by church settings; `MAYBE` never fills the last open slot without leader confirmation). `LATE`/`LEAVE_EARLY` are hard-excluded from roles whose window falls in the affected time.
2. **No double-booking:** volunteer is not already assigned to an overlapping service.
3. **Required skill/certification:** if `ServiceRoleSkill.minExperienceLevel` is set, the volunteer's `VolunteerSkill.experienceLevel` must meet it; if a `TrainingRecord` is required for the role, it must show `completedAt` not null.
4. **Status:** volunteer `status = ACTIVE`. `SUSPENDED`/`INACTIVE` are never candidates.
5. **Min/max staffing:** the solver must not produce a role with fewer than `minRequired` filled unless the eligible pool is genuinely empty (in which case it's reported as a coverage gap, not silently skipped), and never more than `maxAllowed`.
6. **Max consecutive weeks:** a per-church configurable cap (default 3) on consecutive weeks a volunteer can be assigned to the *same* role, to force rotation; a separate, looser cap applies across *any* role to catch cross-role overwork.

## 3. Soft Constraints (weighted scoring — these produce the score, not eligibility)

For each eligible (volunteer, role) pair, compute a weighted score:

```
score = w1 * skillMatch
      + w2 * experienceFit
      + w3 * reliability
      + w4 * preferenceMatch
      + w5 * workloadBalance
      + w6 * fatigueInverse
      + w7 * leaderPriorityBoost
      - w8 * recencyPenalty      // served this exact role very recently
```

Default weights (tunable per church in a future settings panel, not v1 UI):

| Factor | Weight | What it measures |
|---|---|---|
| skillMatch | 0.20 | Volunteer's experience level for required skill vs. role's minimum, normalized 0–1 |
| experienceFit | 0.10 | Overall tenure/experience in the ministry, avoids only ever picking the most senior person |
| reliability | 0.20 | `VolunteerProfile.reliabilityScore` — rolling measure of attendance vs. commitment (see §4) |
| preferenceMatch | 0.15 | Whether this role is in the volunteer's `PreferredRole` list, weighted by their stated priority |
| workloadBalance | 0.15 | Inverse of how many times this volunteer has served in the trailing 8 weeks relative to the ministry average — pulls under-used volunteers up |
| fatigueInverse | 0.10 | Penalizes volunteers who've served the *last 2 consecutive* instances of this service, even if under the hard cap |
| leaderPriorityBoost | 0.05 | Manual leader "prioritize this person" flag for a season (e.g. training someone up) |
| recencyPenalty | 0.05 | Small penalty if they served this exact role last time — encourages variety absent other signal |

All inputs are normalized to `[0,1]` before weighting so weights are comparable and tunable independently.

## 4. Reliability Score

Computed nightly per volunteer (not live, to keep it stable and auditable): `reliabilityScore = (confirmedAndAttended) / (confirmedAndAttended + noShows + lateCancellations*0.5)` over a trailing 12-month window, with a Bayesian prior (start at 0.85 for new volunteers with < 5 data points so a single early miss doesn't tank a brand-new volunteer's score) and floor/ceiling of `[0.1, 1.0]` so nobody becomes mathematically unassignable or automatically over-favored.

## 5. Solve Procedure

1. Build the candidate set: for every open `ServiceRole` on the service, list all volunteers passing hard constraints (§2).
2. Compute the soft-constraint score (§3) for every remaining (volunteer, role) pair → a sparse scoring matrix.
3. Run weighted bipartite matching to maximize total score subject to each role's min/max and each volunteer appearing in at most one role for this service.
4. Where a role would go unfilled (empty candidate set after hard constraints), do **not** force a low-quality match — report it as a `coverage gap` on the `ScheduleRun.summary` and surface it prominently, since an empty slot the leader can see and fix by hand is better than a bad AI assignment that looks resolved.
5. Post-process: enforce the cross-role consecutive-week cap by checking if the matching's chosen volunteer would exceed it; if so, remove that pair from candidates and re-run matching for just the affected role (bounded re-solve, not a full restart).
6. Persist one `Assignment` row per filled slot with `score` and a structured `reasoning` JSON (§6). Persist `ScheduleRun.coveragePct = filledSlots / totalRequiredSlots`.

## 6. Explainability — "Why was John assigned to Camera 2?"

`reasoning` JSON stored per assignment, e.g.:

```json
{
  "candidatesConsidered": 6,
  "hardConstraintsPassed": ["available", "not_double_booked", "skill:camera>=2", "active_status"],
  "factorBreakdown": {
    "skillMatch": 0.9,
    "experienceFit": 0.7,
    "reliability": 0.95,
    "preferenceMatch": 1.0,
    "workloadBalance": 0.6,
    "fatigueInverse": 0.8,
    "leaderPriorityBoost": 0.0,
    "recencyPenalty": -0.1
  },
  "finalScore": 0.83,
  "runnerUp": { "volunteerId": "...", "score": 0.79, "whyNotChosen": "lower reliability (0.7 vs 0.95)" }
}
```

`GET /assignments/:id/explain` turns this into a plain-language sentence: "John was assigned to Camera 2 because he's marked available, meets the required camera skill level (3/5), has a strong reliability score (95%), and listed this role as a top preference. The next-best candidate, Sarah, scored slightly lower mainly due to reliability history." Both the raw JSON and the sentence are returned so the UI can show either.

## 7. Manual Overrides

A leader override (`POST /assignments/:id/override`) always succeeds if the target volunteer is at least hard-constraint-eligible; if the target volunteer *fails* a hard constraint (e.g. lacks the certification), the API returns a warning payload (not a hard block) that the UI surfaces before the leader confirms — leader judgment can override AI, but cannot happen silently: the override is logged with `source = MANUAL_OVERRIDE`, the actor, and the hard-constraint warning shown (if any), so it's auditable later ("why is an uncertified volunteer on Camera 2 this week" is answerable).

## 8. Fairness & Burnout Guardrails

- Burnout risk flag (surfaced in Analytics, §9 of architecture) computed from: consecutive weeks served, trailing-8-week service count vs. ministry average, and self-reported decline reasons mentioning tiredness/overcommitment.
- The scheduler treats workloadBalance and fatigueInverse as first-class scoring factors specifically so burnout is prevented at generation time, not just detected after the fact in analytics.

## 9. Performance

For a typical service (5–15 roles, 20–80 eligible volunteers per ministry), the candidate matrix is small enough for exact weighted bipartite matching in well under a second. For large multi-campus conferences (hundreds of roles/volunteers), the job runs in the BullMQ worker (see architecture §6) with a target of <5s, using constraint propagation to prune the candidate matrix before matching rather than brute-forcing the full cross product.
