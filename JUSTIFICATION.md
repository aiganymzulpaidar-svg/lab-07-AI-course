# JUSTIFICATION: which route, and why

**My recommendation:** value iteration, for a shop manager who pays a delivery fee and knows the transition table (prices, costs and the demand distribution). The conditions that change this answer are in section 4.

## 1. What was held identical

In the notebook, `bellman_backup`, `epsilon_greedy` and `q_update` were written for this lab (see section 6). The shop, the three drivers, the scoring rule and the checks were supplied. I also chose the fee, K = 200.

Both checks passed. `check_bellman_backup` tests the backup with V = 0, with a constant V, and with an uneven V at five state-order pairs. `check_q_learning` tests the greedy choice, the random choice, the share of greedy choices at epsilon = 0.2, and one update on a small example. The checks do not test convergence, tie breaking or a long run.

The same for all routes: the shop in each comparison, gamma = 0.95 (cell `GAMMA = 0.95`), the start stock of 5 units, and the score `score_policy` (exact expected discounted return in an endless shop). The sweep and Q-learning used seeds 0 to 9 (`SEEDS`). Value iteration has no randomness, so it ran once.

Not the same:

- Information. Value iteration reads the table. The other two see only sampled days.
- Days. In Parts 3 and 4b value iteration used 0 days, the sweep 33,000 and Q-learning 100,000.
- Days in Part 4c. The sweep needs at least 2,200 days. At a budget of 1,000 it used 2,200, and at 3,000 it also used 2,200.
- Demand sequences. The seed numbers are the same, but the sweep and Q-learning build their random streams from them in different ways. Their results are not paired day by day.

The code differs from `DECOMPOSITION.md` in details. The transition array has shape (actions, states, states), and the sweep takes a number of 100-day episodes, not a day budget. I did not edit the decomposition after reading the code.

## 2. Why each route behaves as it does

**Value iteration: the Bellman optimality backup is a contraction.** With gamma = 0.95, each sweep shrinks the largest error in V by a factor of at most gamma. So V goes to one fixed point from any start, and the greedy policy there is optimal. I expected it to stop after a finite number of sweeps and to be the best score in every table. On the lecture shop it stopped after 386 sweeps (25,476 backups), with a score of 8,460.2, and no route scored higher. It stops applying when there is no table, when the table is wrong, when the state is too large to list, or when stock alone is not the state (for example, a delivery delay). With a wrong table it would still converge, but to the best policy of the wrong shop.

**Sweep: Monte Carlo estimates inside a fixed family of rules.** It has two kinds of error. The estimation error comes from noise and gets smaller with more days. The family error stays, because the sweep can only return an order-up-to rule. On the lecture shop the optimal policy is "order up to 4 when stock <= 3". This is an order-up-to rule, and all ten seeds picked level 4: regret 0.0. With K = 200 the optimal policy is "order up to 6 when stock <= 2". It waits until the stock is low and then orders more, so it pays the fee less often. An order-up-to rule cannot separate "when to order" from "how high to fill". The best level was still 4, with regret 983.3, and more days did not remove it: 983.3 at 29,700 days and at 99,000 days. At small budgets noise adds to it: mean 1,004.2 and worst 1,192.5 at 2,200 and 9,900 days. The route stops applying when the good policy is outside the family, or when there is no simulator and each level must be tried on real days.

**Q-learning: stochastic approximation of the same fixed point.** Each day gives one noisy sample of the Bellman target. The theory for tables says Q converges to the optimal Q if every state-order pair is visited again and again, and if the step sizes have an infinite sum but a finite sum of squares. The step `0.5 / (1 + n / 50)` meets the step condition, and epsilon = 0.2 keeps trying all legal orders in the states that are visited. This theory is about the limit. It promises nothing at 1,000 or 100,000 days. The run agrees: mean regret with K = 200 fell from 641.8 at 1,000 days to 46.2 at 30,000 days, but at 100,000 days it was 86.2 with a worst seed of 373.9. The route is not family-limited like the sweep, since it can represent any table policy. It stops applying when the table of pairs is too large to visit, or when demand changes over time: a step that keeps shrinking adapts more and more slowly.

## 3. What was measured

Conditions: exact score, gamma = 0.95, start stock 5, seeds 0 to 9. Q-learning: alpha = 0.5, half-life 50, epsilon = 0.2 (the defaults, not changed). Sweep in Parts 3 and 4b: 30 episodes of 100 days for each of 11 levels. Regret = optimum minus score, in tenge. All numbers are in the notebook outputs and in `results.json`. Run times depend on the machine.

**Lecture shop (K = 0), optimum 8,460.2**

| Route | Days | Mean score | sd | Min | Max | Mean regret |
|---|---|---|---|---|---|---|
| Sweep | 33,000 | 8,460.2 | 0.0 | 8,460.2 | 8,460.2 | 0.0 |
| Value iteration | 0 | 8,460.2 | one run | 8,460.2 | 8,460.2 | 0.0 |
| Q-learning | 100,000 | 8,421.0 | 41.5 | 8,341.5 | 8,460.2 | 39.2 |

**Fee K = 200, optimum 6,065.5**

| Route | Days | Mean score | sd | Min | Max | Mean regret |
|---|---|---|---|---|---|---|
| Sweep | 33,000 | 5,082.2 | 0.0 | 5,082.2 | 5,082.2 | 983.3 |
| Value iteration | 0 | 6,065.5 | one run | 6,065.5 | 6,065.5 | 0.0 |
| Q-learning | 100,000 | 5,979.3 | 108.2 | 5,691.6 | 6,044.3 | 86.2 |

**Why K = 200.** In table 4a the regret of the best order-up-to rule was 0.0, 54.3, 352.1, 983.3, 1,896.2 and 2,864.5 for fees 0, 50, 100, 200, 300 and 400. At 200 the loss is clear. The fee also equals the margin of one unit (200 tenge), so it is easy to explain to a manager, and it is not the most extreme value in the table.

**Same number of days, K = 200**

| Budget | Q mean | Q sd | Q worst | Sweep days used | Sweep mean | Sweep worst |
|---|---|---|---|---|---|---|
| 1,000 | 641.8 | 355.3 | 1,424.8 | 2,200 | 1,004.2 | 1,192.5 |
| 3,000 | 351.4 | 221.3 | 747.6 | 2,200 | 1,004.2 | 1,192.5 |
| 10,000 | 204.6 | 203.2 | 687.3 | 9,900 | 1,004.2 | 1,192.5 |
| 30,000 | 46.2 | 40.5 | 135.5 | 29,700 | 983.3 | 983.3 |
| 100,000 | 86.2 | 108.2 | 373.9 | 99,000 | 983.3 | 983.3 |

All entries after "Budget" are regret, except "Sweep days used". Q-learning had the lower mean regret at every budget. At 1,000 days its worst seed (1,424.8) was worse than the sweep's worst (1,192.5), although the sweep used more days there.

I compare regret because the optimum itself changes with the fee (8,460.2 against 6,065.5), so raw scores from two shops do not show how good a route is. Regret also stays meaningful if a score is negative. Using the same fixed seeds for each route and budget makes the run repeatable and stops me from picking lucky seeds.

## 4. The choice, and what would reverse it

**The manager.** One product, a delivery fee near 200 tenge, stable demand, and enough knowledge to write the table: price, unit cost, holding cost, shortage cost, fee and the demand distribution. For this manager a real day is expensive, because it is a real day of trading.

**Choice: value iteration.** It has regret 0.0, uses 0 days, has no seed spread, and on this shop took a small fraction of a second (0.02 s per run in Colab with K = 200). Against it:

- The sweep gives a very simple rule, but loses 983.3 with K = 200, and more days do not help.
- Q-learning reaches a mean regret of 86.2 after 100,000 days and 46.2 after 30,000. A single run can be much worse (373.9 at 100,000). It needs far more days than a real shop has.

The result of value iteration can also be given to staff as one sentence: order up to 6 when the stock is 2 or less.

**What would reverse the choice**

| Condition | Choose instead | Reason |
|---|---|---|
| No delivery fee (K = 0) | Order-up-to sweep is good enough | Regret 0.0, and the rule is simple. Value iteration is also optimal, so this is a choice for simplicity when only a simulator exists. |
| No table, but a trusted simulator, K = 200, many simulated days | Q-learning | Mean regret 86.2 or 46.2 against 983.3 for the sweep. Test each run in the simulator before using it, because without a table there is no exact score. |
| No table, and the worst case matters at about 1,000 days | Neither is safe; the sweep has the better worst case | Worst regret 1,192.5 (sweep, 2,200 days) against 1,424.8 (Q-learning, 1,000 days). |
| The state is too large for a table (many products, delivery delay) | A method that does not list all states | Value iteration and tabular Q-learning both need tables. This was not tested. |
| Only real days exist | Estimate demand from records, then run value iteration | This was not tested. Sales records hide unmet demand, so the estimate can be too low. |

## 5. What this comparison cannot settle

- One product, one demand distribution, one start state and one gamma. Only the fee was changed.
- Ten seeds. At 100,000 days the sd of Q-learning's regret (108.2) is larger than its mean (86.2). The difference between 30,000 days (46.2) and 100,000 days (86.2) is smaller than that spread, so I do not claim that more days made it worse. I also cannot claim that they made it better.
- The settings alpha, half-life and epsilon were not varied. Other settings can change Q-learning's numbers and the budget needed.
- The score measures only the final policy. It does not count the money lost while Q-learning explores. If it learned in a real shop, that cost would matter.
- Value iteration had the true table. Its regret of 0.0 says nothing about a table estimated from data. This is the largest gap in my recommendation.
- The sweep tested only order-up-to rules. A sweep over rules with two numbers (reorder point and target) could contain the optimal policy shown here. So the 983.3 is a limit of this family, not of simulation in general.
- Run times come from one Colab session and are only indicative.

Next I would run: value iteration on a table estimated from 1,000 days of censored sales, scored on the true shop; a two-number sweep with the same day budgets; and Q-learning with more seeds and several step-size settings. Until then, my claim in section 4 is limited to a manager whose table is correct. The ranking of value iteration first follows from the theory under that condition. The ranking of Q-learning above the sweep rests on these ten seeds and one fee.

## 6. AI-use declaration

I used Claude (Anthropic, model Claude Sonnet 5.5) for this assignment, and it did the main work. Claude wrote `DECOMPOSITION.md` from the README before it opened the notebook or `lab07_core.py`. It then wrote `bellman_backup`, `epsilon_greedy` and `q_update`, chose the fee K = 200, first ran the notebook cell by cell in its own cloud Linux environment, and wrote the text of this file, including the recommendation. The submitted notebook is a later run in Google Colab. Its printed results match Claude's run, except the run times. The shop, harness and checks were supplied by the course.
