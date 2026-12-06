# DECOMPOSITION — the task in named parts, before any code

**The task:** Given the shop, obtain an ordering policy by each of three routes (order-up-to sweep, value
iteration, Q-learning), score all three by one rule, see what changes when one condition of the shop
changes, and recommend one route in writing.

I wrote this from the README only, before opening the notebook.

## 1. The subproblems

I split the task into seven parts. Parts S1 and S7 are shared, S2–S4 are the three routes, S5–S6 are the experiments.

| # | Subproblem | What it does |
|---|---|---|
| S1 | Shop and scoring rule | Describes the shop (stock 0..10, orders, demand, prices, delivery fee K, γ = 0.95) and gives one score for any policy: the exact expected discounted return from stock 5 in an endless shop. Regret = optimum − score. |
| S2 | Route A: order-up-to sweep | Simulates the shop for every level S = 0..10 and keeps the level that did best. Needs only a simulator. |
| S3 | Route B: value iteration | Uses the model (P and R). I write the backup Q(s,a) = R(s,a) + γ Σ P(s'│s,a) V(s'); the driver repeats it until V stops changing and takes the best order in each state. |
| S4 | Route C: Q-learning | Learns from days only. I write ε-greedy (choose an order) and the Q-learning update (change one Q entry after one day). The driver runs the days. |
| S5 | Fair comparison | Runs S2–S4 on the lecture shop with the same γ, the same scoring rule (S1) and the same 10 seeds, and makes one table: score, regret, spread over seeds, days used, backups, time. |
| S6 | Change one condition | Picks a delivery fee K > 0 where order-up-to clearly loses, repeats S5 at that fee, and compares Q-learning and the sweep at equal day budgets (1,000 to 100,000 days). |
| S7 | Decision and report | Saves the numbers (results.json) and recommends one route in JUSTIFICATION.md, using only numbers from S5–S6. |

**Is it complete, with no overlap?** Every sentence of the task maps to exactly one part: "obtain a policy
by three routes" → S2, S3, S4; "score by one rule" → S1; "compare" → S5; "change one condition" → S6;
"recommend in writing" → S7. A reader can check this by going through the task sentence by sentence.
The routes never score themselves: they only return a policy, and only S1 gives scores. So scoring is not
done twice.

**Could the set be smaller?** I could merge S5 and S6, because S6 runs the same comparison again. I kept
them apart because S6 changes the shop and adds the day-budget question; if they were one part, a mistake
in the fee setting could not be separated from a mistake in the comparison itself. I also kept S1 apart
from the routes so that all three are judged by the same rule.

## 2. Inputs, outputs and data flow

| # | Input | Output |
|---|---|---|
| S1 | shop parameters (capacity 10, price, unit cost, demand distribution, fee K ≥ 0), γ = 0.95, a policy | `P[a, s, s']` shape (11, 11, 11), `R[s, a]` shape (11, 11), `mask[s, a]` (which orders fit), score (float, tenge) |
| S2 | simulator from S1, number of episodes, seed | best level S (int) → a policy table (11 states × 11 actions), days used (int) |
| S3 | `P`, `R`, `mask`, γ, value vector `V` shape (11,) | `Q` shape (11, 11); after the loop: policy, number of sweeps and backups |
| S4 | simulator from S1, number of days, seed, ε = 0.2, α = 0.5 with decay α/(1 + n/50), γ | `Q` table (11, 11) with −inf for orders that do not fit; greedy policy, days used, backups |
| S5 | policies from S2–S4, score from S1, seeds 0..9 | table per route: mean score, regret, sd/min/max, days, backups, sec/run |
| S6 | fee K, the S5 procedure, budgets (1,000 … 100,000 days) | same table at fee K; regret (mean, sd, max) of Q-learning and the sweep per budget |
| S7 | tables from S5 and S6 | results.json, JUSTIFICATION.md |

**Data flow (in order):**
1. S1 builds the shop and the scoring rule.
2. S1 → S2, S3, S4: each route gets the shop (S3 gets the model `P`, `R`; S2 and S4 only the simulator).
3. S2, S3, S4 → S1: each policy is scored by the same rule.
4. S3's score is the optimum → regret for S2 and S4 (S5).
5. S5 is repeated at fee K, plus the budget table (S6).
6. S5 + S6 → S7.

**Can each part be built alone?** Yes, from the shapes above. For example, S3 needs only `P`, `R`, `mask`,
`V`, γ and must return `Q` with shape (11, 11). **When something goes wrong:**
- S3 does not converge → stop after a maximum number of sweeps and report it instead of returning a policy silently.
- A route chooses an order that does not fit on the shelf → `mask` must block it; ε-greedy picks random orders only among allowed ones, and Q holds −inf for the rest.
- A Q-learning state was never visited → its greedy order is not reliable; this shows up as a bad score and a large spread over seeds.
- A check (backup or Q-learning test) fails → do not run S5 at all, fix the code first.

## 3. Constraints, assumptions and the reason for the split

**Constraints:**
- S2 and S4 may use only simulated days, not `P` and `R`. S3 may use the model but no days.
- All routes must share the same shop, γ = 0.95, the same score (S1) and the same 10 seeds (S5, S6).
- Only one condition changes in S6 (the fee K); everything else stays as in S5.
- S7 may only quote numbers that the notebook printed.

**Assumptions:**
- The model `P`, `R` is correct and the demand does not change over time (matters for S3 and for the scores in S1).
- The order arrives at once and the shop never ends (matters for S1 and for the Q-learning update on the last day of an episode, which still looks ahead).
- 10 seeds are enough to see the spread (matters for S5–S6).
- Q-learning's default α and ε are reasonable; I do not tune them (matters for S4).

**Why this split:** it follows what each route *needs* (simulator, model, experience), so each route
can be swapped or tested alone, while S1 keeps the comparison fair.

**Alternative I rejected:** splitting by notebook part (Part 1, 2a, 2b, 3, 4, 5). I rejected it because the
scoring rule would then be hidden inside Part 1 and look like it belongs to one route, and the
"change one condition" part would mix the fee experiment with the budget experiment without saying that
both are the same comparison repeated.

**The assumption that would hurt most if wrong:** that the model `P`, `R` is known and correct. Value
iteration's answer is "optimal" only for that model, and all regrets are measured against it. A real
shop manager usually does not have this table.
