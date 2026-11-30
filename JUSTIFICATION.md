# JUSTIFICATION — which route, and why

## 1. What was held identical
(Dimension: Correct Application of the Candidate Strategies.)
- **Order-up-to sweep:** simulates 100-day episodes for every level S = 0..10 and keeps the level with the best mean return. On the lecture shop (fee 0) it picked level 4 on all 10 seeds (regret 0.0). With fee K = 200 it also picked level 4 on all 10 seeds, scoring 5,082.2 tenge against the optimum 6,065.5 (regret 983.3).
- **Value iteration:** my `bellman_backup` computes Q(s,a) = R(s,a) + γ Σ P(s'|s,a) V(s') as `reward + gamma * einsum("ast,t->sa", p_next, v)`. It passed check_bellman_backup. With fee 0 it needed 386 sweeps (25,476 backups, 0 days) and gives the optimum 8,460.2 tenge; with K = 200 it used 24,882 backups, 0 days, optimum 6,065.5 tenge.
- **Q-learning:** `epsilon_greedy` draws a uniformly random legal order with probability ε and otherwise the best legal order. `q_update` implements Q(s,a) ← Q(s,a) + α[r + γ max Q(s',·) − Q(s,a)] with the max over legal orders of s' only, and no cut-off at the end of the 100-day episode (truncation, not termination). Both passed check_q_learning. I used the default α = 0.5, half-life 50, ε = 0.2 (I did not change them).

## 2. Why each route behaves as it does
(Dimension: Grounding in Computational Principles.)
Value iteration applies the Bellman optimality backup, which is a contraction with factor γ = 0.95, so it converges to the unique fixed point V*; with the true P and R the greedy policy is optimal for the endless shop, which is exactly what the scoring rule measures. This is why its regret is 0.0 by definition.
Q-learning is a stochastic-approximation version of the same backup: it replaces the expectation over s' by one sampled day, so it needs no model but needs enough visits of every (state, action) pair (exploration, ε) and a decaying step size to settle. Its estimates are noisy, so different seeds give different policies.
The order-up-to sweep searches only the family "bring the shelf up to S every morning". With a delivery fee the optimal policy is of a different form (value iteration's policy is "order up to 6 when stock <= 2": wait, then order a lot), which the sweep family does not contain. So its loss is structural: more simulation cannot remove it.

## 3. What was measured
(Dimension: Empirical Evidence for the Choice.)
Lecture shop (K = 0), 10 seeds, Q-learning with 100,000 days, optimum 8,460.2 tenge:
- sweep: regret 0.0 (33,000 days, 0.71 s/run); value iteration: regret 0.0 (0 days, 0.02 s);
- Q-learning: mean regret 39.2, score sd 41.5, worst seed score 8,341.5 (4.22 s/run).

Shop with fee K = 200 tenge, 10 seeds, 100,000 days for Q-learning, optimum 6,065.5 tenge:
- sweep: mean regret 983.3, sd 0.0 (all seeds the same level 4);
- value iteration: regret 0.0, 0 days, 0.02 s;
- Q-learning: mean score 5,979.3, sd 108.2, min 5,691.6, max 6,044.3, mean regret 86.2.

Same number of days for Q-learning and the sweep (K = 200, 10 seeds):

| days | Q-learning regret mean (sd, max) | sweep episodes / days used | sweep regret mean (max) |
|---|---|---|---|
| 1,000 | 641.8 (355.3, 1,424.8) | 2 / 2,200 | 1,004.2 (1,192.5) |
| 3,000 | 351.4 (221.3, 747.6) | 2 / 2,200 | 1,004.2 (1,192.5) |
| 10,000 | 204.6 (203.2, 687.3) | 9 / 9,900 | 1,004.2 (1,192.5) |
| 30,000 | 46.2 (40.5, 135.5) | 27 / 29,700 | 983.3 (983.3) |
| 100,000 | 86.2 (108.2, 373.9) | 90 / 99,000 | 983.3 (983.3) |

Q-learning's mean regret is below the sweep's at all five budgets. More days did not always help: the mean regret at 100,000 days (86.2) is higher than at 30,000 days (46.2), and the spread is larger (sd 108.2 vs 40.5), so this difference is of the order of the seed spread.


## 4. The choice, and what would reverse it

(Dimension: Defence of the Selected Solution.)

My choice is **value iteration, if the manager has the model (P and R)**. At K = 200 it reaches the optimum (regret 0.0) with 0 days of experience and 0.02 s, while Q-learning with 100,000 days still has mean regret 86.2 and a worst seed of 373.9, and the sweep loses 983.3 tenge for good.
If the model is not available, I would choose Q-learning over the sweep: it beat the sweep's mean regret at every budget I tried (e.g. 641.8 vs 1,004.2 at 1,000 days). But its days are real days: 1,000 days is about 2.7 years, 30,000 days about 82 years, 100,000 days about 274 years of a real shop. A real manager can afford only the smallest budget, and there Q-learning's worst seed (1,424.8) is worse than the sweep's worst (1,192.5). So Q-learning is justified mainly when it can be trained in a simulator, and then its policy is used in the real shop.
The sweep is the cheapest route (only a simulator) and is optimal when no fee exists (K = 0: regret 0.0), but with K = 200 it cannot be trusted.


## 5. What this comparison cannot settle
(Dimension: Limits and Sensitivity of the Conclusion.)

All numbers come from one synthetic shop, γ = 0.95, one fee (K = 200 for Parts 4b and 4c; K = 0 for Part 3), 10 seeds, and the default Q-learning settings (α = 0.5, half-life 50, ε = 0.2, not tuned). A difference smaller than the seed spread (Q-learning sd 108.2 at 100,000 days, 40.5 at 30,000) is not a finding; in particular I do not claim that 30,000 days is better than 100,000 days in general.
The sweep's numbers at small budgets are not comparable day for day: it needs at least 2 episodes per level, so for 1,000 and 3,000 days it used 2,200 days. Value iteration is exact only if P and R are correct; a wrong demand model would give a confident but wrong policy, and I did not test this. A different fee, demand or capacity could change the ranking.
## 6. AI-use declaration

I used Claude only when needed and in accordance with the course's AI use policy to draft `bellman_backup`, `epsilon_greedy`, `q_update`, and the structure of `DECOMPOSITION.md` and `JUSTIFICATION.md`. Everything else I did myself, and every number above comes from my own notebook run.
