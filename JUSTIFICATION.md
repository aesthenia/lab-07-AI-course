# JUSTIFICATION — which route, and why

All numbers below come from my notebook run (`lab07_three_routes.ipynb`) and are also in `results.json`.
Settings for every number unless I say otherwise: γ = 0.95, score = exact expected discounted return from
stock 5 in the endless shop, the same 10 seeds (0–9), Q-learning with α = 0.5 decaying as α / (1 + n/50)
and ε = 0.2 (the defaults, I did not change them), Q-learning 100,000 days, sweep 30 episodes per level
(33,000 days). "Lecture shop" means fee K = 0; "fee shop" means K = 250 tenge per delivery. I ran the notebook in Google Colab.

## 1. What was held identical

**What I wrote and what was supplied.** I wrote three functions: `bellman_backup` (value iteration's
one-step lookahead Q(s,a) = R(s,a) + γ Σ P(s'|s,a) V(s')), `epsilon_greedy` (random legal order with
probability ε, otherwise the best legal order) and `q_update` (move Q(s,a) a step α towards
r + γ·max Q(s',a') over legal a'). Everything else was supplied: the shop, the drivers, the sweep,
`score_policy` and `compare_strategies`.

**Checks.** `check_bellman_backup: all three tests passed` and `check_q_learning: all tests passed`.
They test that the backup gives the right Q on small cases (one built from the shop's own rules), that
ε-greedy is greedy at ε = 0, only picks legal orders and spreads them at ε = 1, picks the greedy order
about 80–90 % of the time at ε = 0.2, and that the update changes only one entry by the right amount.
They do **not** test whether Q-learning learns a good policy in the long run; that is only seen in the
scores of Parts 3 and 4.

**What was the same.** One shop at a time, γ = 0.95, one scoring rule (`score_policy`) for all three
routes, and the same 10 seeds for the two routes with randomness. In the notebook this is visible in
the cell with `GAMMA` and `SEEDS` and in `compare_strategies(...)`, which takes the same shop and seeds
for all routes.

**What was not the same:** the information and the days each route used. Value iteration used the model
and 0 days; the sweep used 33,000 simulated days; Q-learning used 100,000 days. Part 4c fixes this by
giving the sweep and Q-learning the same budget of days (except that the sweep needs at least 2,200 days).

## 2. Why each route behaves as it does

**Value iteration — Bellman optimality backup with a known model.** Every sweep applies
V(s) ← max_a [R + γ Σ P V], which is a contraction for γ < 1, so V moves to the one fixed point, the
optimal values. *Expectation:* the exact optimum, no randomness. *Run:* on the lecture shop it stopped
after 386 sweeps (25,476 backups, 0 days) with score 8,460.2, and on the fee shop it found a policy that
none of the order-up-to rules can express: "order up to 6 when stock <= 1". *Where it stops applying:* when
P and R are not known or are wrong (for example demand changes), and when the state space is too big
for a table. Then its "optimum" is only optimal for a wrong model.

**Order-up-to sweep — search inside a fixed family of rules, scored by simulation.** It can only be as
good as the best rule in the family "top the shelf up to S". *Expectation:* perfect when the optimal
policy is of that form, a fixed gap when it is not. *Run:* on the lecture shop the optimum is
"order up to 4", so the sweep picked level 4 with regret 0.0 on all 10 seeds. On the fee shop the optimum
waits and orders bigger batches (because each delivery costs 250), so no level is right: the sweep again
picked level 4 and has regret 1,427.0 on every seed, and more days do not help (1,427.0 at 30,000 and at
100,000 days). *Where it stops applying:* whenever there is a fixed delivery fee or any other cost that
makes "wait, then order a lot" better.

**Q-learning — sampled Bellman backups with exploration (ε-greedy) and a decaying step size.** It needs
no model, only days, and it can learn any table policy, not just order-up-to. *Expectation:* it should
get close to the optimum with enough days, but with noise, because every update uses one random day.
*Run:* on the fee shop with 100,000 days its regret was 55.4 (sd 30.7 across seeds, worst 98.5), far
better than the sweep's 1,427.0. With more days its mean regret went down: 651.1, 353.0, 143.1, 74.9, 55.4
from 1,000 to 100,000 days, as the decaying step size should give. On the lecture shop its regret was 39.2 (sd 41.5) — worse than the sweep's
0.0, because there the simple family already contains the optimum. *Where it stops applying:* when there
are not enough days (each real day costs a real day), when exploration is too risky in a real shop, and
when the step size is badly chosen: the README shows that a constant α = 0.1 gets worse with more days.

## 3. What was measured

**Lecture shop (K = 0), 10 seeds:**

| route | score mean | sd | regret mean | days | backups |
|---|---|---|---|---|---|
| order-up-to sweep | 8,460.2 | 0.0 | 0.0 | 33,000 | 0 |
| value iteration | 8,460.2 | – | 0.0 (optimum) | 0 | 25,476 |
| Q-learning | 8,421.0 | 41.5 | 39.2 | 100,000 | 100,000 |

**Fee shop (K = 250), 10 seeds:**

| route | score mean | sd | min | max | regret mean | days |
|---|---|---|---|---|---|---|
| order-up-to sweep | 4,237.7 | 0.0 | 4,237.7 | 4,237.7 | 1,427.0 | 33,000 |
| value iteration | 5,664.7 | – | – | – | 0.0 (optimum) | 0 |
| Q-learning | 5,609.3 | 30.7 | 5,566.3 | 5,664.7 | 55.4 | 100,000 |

**Same days for both sample routes (fee shop K = 250, 10 seeds), regret in tenge:**

| days | Q-learning mean | sd | max | sweep days used | sweep mean | sweep max |
|---|---|---|---|---|---|---|
| 1,000 | 651.1 | 398.8 | 1,310.8 | 2,200 | 1,449.0 | 1,646.7 |
| 3,000 | 353.0 | 349.6 | 977.2 | 2,200 | 1,449.0 | 1,646.7 |
| 10,000 | 143.1 | 114.6 | 417.2 | 9,900 | 1,449.0 | 1,646.7 |
| 30,000 | 74.9 | 47.7 | 182.0 | 29,700 | 1,427.0 | 1,427.0 |
| 100,000 | 55.4 | 30.7 | 98.5 | 99,000 | 1,427.0 | 1,427.0 |

Q-learning's mean regret is below the sweep's at every budget.

**Why fee K = 250.** In table 4a the gap between the best order-up-to rule and the optimum grows with the
fee: 54.3 at K = 50, 352.1 at K = 100, 983.3 at K = 200, 1,896.2 at K = 300. At 50 the gap is too small to
tell the routes apart against Q-learning's spread. I wanted a fee where the order-up-to rule loses clearly
but the shop still makes a good profit, so I took 250, between 200 and 300 (not the 200 from the README
example, so that the run is my own). At K = 250 the sweep loses 1,427.0, about 25 % of the optimum 5,664.7,
and the optimum is still well above zero.

**Why regret and the same seeds.** With a fee the scores can be close to zero or negative, so a
percentage means nothing; regret (optimum − score) is in tenge and always ≥ 0, so it reads directly as
"how much this route loses". The same seeds mean every route sees the same random demand, so a difference
comes from the route and not from luck. Anyone can reproduce the run: the code, seeds and settings are in
the notebook and in `results.json`.

## 4. The choice, and what would reverse it

**Manager A knows the shop** (demand distribution, prices, costs, so the table P and R): **value
iteration.** It is exactly optimal, uses 0 days and about 25,000 backups (a fraction of a second). Against
the sweep it wins by 1,427.0 tenge on the fee shop; against Q-learning with 100,000 days by 55.4 on average
and by up to 98.5 on the worst seed. Nothing in my numbers beats it.

**Manager B knows only the days that have passed** (no table): **Q-learning, not the sweep**, when there is
a delivery fee. At every budget it had lower mean regret than the sweep (651.1 vs 1,449.0 at 1,000 days,
74.9 vs 1,427.0 at 30,000). But one day of experience costs one real day, and a realistic budget is about
1,000–3,000 days (3–8 years). There Q-learning's spread is large: at 1,000 days its sd is 398.8 and its worst seed lost 1,310.8.
That is still better than the sweep's worst (1,646.7), but one run can be far from the average. So for
Manager B, Q-learning wins, but a single run at a realistic budget is uncertain.

**What would reverse the choice:**
- **No delivery fee:** on the lecture shop the sweep was already optimal (regret 0.0) and Q-learning lost
  39.2 even after 100,000 days, so the simple sweep should be chosen.
- **The model is known but wrong** (demand changed): value iteration's policy is no longer optimal, and a
  learning route that uses real days may be better.
- **Very small budget and a manager who cannot accept a bad year:** the sweep has almost no spread
  (sd 0.0 at 30,000 days), Q-learning at 1,000 days has sd 398.8, so a cautious manager may prefer the
  predictable rule.

## 5. What this comparison cannot settle

- **One shop, one demand distribution, one γ.** I only varied the fee (0 and 250, plus the 4a table). I
  did not test other demand shapes, bigger shops or delivery delays.
- **10 seeds only.** Some differences are smaller than the spread: on the lecture shop Q-learning's regret
  39.2 is about the size of its sd 41.5. At K = 250, Q-learning at 30,000 days (74.9, sd 47.7) and at
  100,000 days (55.4, sd 30.7) differ by less than the spread, so I cannot say that the extra 70,000 days
  really helped. The README also shows that at K = 200 the regret went up from 30,000 to 100,000 days, so
  "more days" is not always better.
- **I did not tune Q-learning** (α, half-life, ε are the defaults). Other settings could change its curve.
- **All "days" are simulated.** The real cost of exploration (ordering wrong on purpose in a real shop)
  is not in the score.
- **Time per run** is from one machine and is only indicative.

What I would run next: more seeds (for example 50) for the budget table, a few ε and α settings, and a
route that learns the demand from the days and then runs value iteration on that estimated model. So my
claim in section 4 holds for this shop and this fee: value iteration if the table is known, Q-learning
over the sweep if there is a fee (I measured K = 250) and only days, but with a wide spread at realistic budgets.

## 6. AI-use declaration

I used Claude (an AI assistant by Anthropic) in this lab.

- **DECOMPOSITION.md:** Claude helped me write the split into seven subproblems from the README, before the
  notebook was opened. I committed it first.
- **Code:** Claude wrote the three functions (`bellman_backup`, `epsilon_greedy`, `q_update`). I checked
  them against the two equations in the notebook, and both supplied checks passed.
- **Running the notebook:** I pasted the three functions into the notebook myself and ran it top to bottom
  in Google Colab. I chose the fee K = 250 myself after looking at table 4a. All numbers in this document
  were copied from my Colab run.
- **This document:** Claude drafted the text from the notebook outputs. I read it, checked the numbers
  against `results.json` and made sure I can explain each principle (Bellman backup, contraction, ε-greedy
  exploration, sampled vs expected updates).
