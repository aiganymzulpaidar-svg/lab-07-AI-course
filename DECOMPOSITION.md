# DECOMPOSITION: the task in named parts, before any code

Task: get an ordering policy for the shop by three routes (order-up-to sweep, value iteration, Q-learning), score all three by one rule, see what changes when one condition changes, and recommend one route.

This file was written from the README only, before the notebook and `lab07_core.py` were opened. Names and shapes below are my design, not copied from the code.

## 1. The subproblems

| Name | What it does | What it does not do |
|---|---|---|
| P1 Shop | Defines one shop for a given configuration, in two views: a simulator (one day at a time) and a model (transition table and rewards). | Does not choose or score a policy. |
| P2 Scoring | Gives any legal policy one number: exact expected discounted return from 5 units, endless shop, gamma = 0.95. | Does not know which route made the policy. |
| P3 Sweep | Tries order-up-to-S rules with the simulator and returns the one that looks best. | Does not read the model. |
| P4 Value iteration | Repeats the Bellman optimality backup on the model until values stop moving, then takes the greedy policy. | Does not draw any days. |
| P5 Q-learning | Learns Q(s, a) from sampled days with epsilon-greedy choice and a one-step update, then takes the greedy policy. | Does not read the model. |
| P6 Experiments | Runs P3 to P5 under the same conditions (fee, seeds, day budgets) and calls P2 for every result. | Does not change any route. |
| P7 Recommendation | Turns the tables and a description of the manager into a written choice with its limits. | Does not produce new numbers. |

Completeness check: every verb in the task has one owner. "Obtain" is P3, P4, P5. "Score" is P2. "Change one condition" is P6. "Recommend" is P7. P1 is the shared input. No subproblem both makes a policy and scores it.

A smaller set could put P2 inside P6. I keep them apart because P2 must be a pure function of (policy, shop): the same for every route and testable alone. P3, P4 and P5 stay apart because they need different information.

## 2. Inputs, outputs and data flow

Symbols: nS = number of stock levels, nA = number of order sizes. Some orders may be illegal in some states.

| Part | Inputs | Outputs | If the input or result is not usable |
|---|---|---|---|
| P1 | config: prices, costs, capacity, demand law, delivery fee K (float >= 0) | step(s, a, rng) -> (s', r); P float[nS, nA, nS]; R float[nS, nA]; legal bool[nS, nA] | Reject K < 0 or rows of P (legal pairs) that do not sum to 1. |
| P2 | policy int[nS] (order for each stock), P, R, legal, gamma, s0 = 5 | score: float (tenge); value vector float[nS] | An illegal order is an error. It is not silently clipped. |
| P3 | step(), candidate levels S, day budget N, seed | policy int[nS], chosen S, days used | If N cannot cover every candidate, report the minimum and the days really used. |
| P4 | P, R, legal, gamma, tolerance, iteration limit | V float[nS], Q float[nS, nA], policy int[nS], number of backups, converged: bool | If the limit is reached first, report converged = False and do not call the policy optimal. |
| P5 | step(), legal, gamma, day budget N, step size alpha, epsilon, seed | Q float[nS, nA], policy int[nS], days used | Greedy choice is over legal orders only. States seen little give weak entries; the score shows the cost. |
| P6 | list of fees, seeds (10), budgets | table rows: route, fee, budget, seed, score, regret, days, backups, seconds | A failed run is shown as failed, not dropped from the mean. |
| P7 | P6 tables, manager's information and cost of a day | recommendation, reversal conditions, limits | If a difference is smaller than the seed spread, say it is not a finding. |

Data flow, in order:

1. config -> P1.
2. P1 simulator -> P3 and P5. P1 model -> P4 and P2.
3. policies from P3, P4, P5 -> P2 -> scores.
4. regret = P2 score of the P4 policy minus P2 score of the route.
5. P6 repeats steps 1 to 4 for the lecture shop, a fee K > 0 and several budgets.
6. P6 tables -> P7.

## 3. Constraints, assumptions and the reason for the split

Constraints:

- P2, P6: same shop, gamma, start state, scoring rule and ten seeds for every compared route.
- P3, P5: may use sampled days and the list of legal orders, never P or the expected rewards.
- P4: may use the model and no sampled days.
- P6: one condition changes at a time (here the delivery fee).
- All: numpy only, runs in Colab, synthetic data.

Assumptions:

| Assumption | Matters for |
|---|---|
| The stock level is the whole state (demand does not depend on past days, delivery arrives at once). | P3, P4, P5 |
| The demand law does not change over time. | all routes |
| The table P, R is correct for the shop being scored. | P4, P2 |
| The simulator draws from the same law as the table. | P3, P5 against P2 |
| The state and action sets are small enough to store as tables. | P4, P5, P2 |
| An endless shop with gamma = 0.95 is what the manager cares about. | P2 and the ranking |

Why this split: the boundaries follow the information each part is allowed to use (model, simulator, or neither). This makes the fairness rule visible: if a route takes an input it should not have, it appears in its interface.

Rejected alternative: split by route into three complete pipelines, each with its own shop setup, run loop, scoring and plots. It is easy to write in parallel, but scoring and seeds would exist three times and could differ without anyone noticing. Then a gap between two routes could come from the harness and not from the method.

The assumption that would hurt most if wrong: that the table and simulator describe the real shop. All scores are computed from the table, and value iteration is optimal only for that table. If real demand is different or changes with the season, the ranking can change.
