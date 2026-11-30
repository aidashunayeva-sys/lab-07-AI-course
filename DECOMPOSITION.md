# DECOMPOSITION — the task in named parts, before any code

## 1. The subproblems
(Dimension: Subproblem Identification and Boundaries.)
1. **Shop model (simulator + exact table).** Defines states (stock 0..10), actions (order size that fits capacity), demand, rewards and transition table P. It does not choose any policy.
2. **Scoring.** `score_policy` computes the exact expected discounted return from stock 5 (γ = 0.95, endless shop). It does not learn; it only evaluates a given policy.
3. **Order-up-to sweep.** Tries every level S, scores each one, keeps the best. Needs only a simulator/scorer.
4. **Value iteration.** Needs P and R. Repeats the Bellman backup until V stops moving, then extracts the greedy policy. My part: the backup.
5. **Q-learning.** Needs only sampled days (s, a, r, s'). Two parts of mine: the choice (ε-greedy) and the update.
6. **Comparison and reporting.** Runs all routes on the same shop, γ, scoring rule and ten seeds; reports regret, env steps, backups, sec/run, sd/min/max.

## 2. Inputs, outputs and data flow
(Dimension: Specification of Inputs, Outputs and Data Flow.)
- Backup: in `p_next (A,S,S)`, `reward (S,A)`, `mask (S,A)`, `v (S,)`, `gamma` → out `q (S,A)`.
- Value iteration driver: calls the backup, takes the max over legal orders, repeats until V stops changing → out V, policy, backups count.
- ε-greedy: in `q` row, `mask`, ε, rng → out one legal action.
- Q-update: in one transition (s, a, r, s'), α, γ, mask → in-place change of one Q entry.
- Q-learning driver: action → shop → (r, s') → update → next day. Policy = argmax of Q.
- Every policy → `score_policy` → regret = optimum (value iteration) − score → tables → `results.json`.

## 3. Constraints, assumptions and the reason for the split
(Dimension: Constraints, Assumptions and Justification of the Split.)

- Constraints: numpy only; synthetic shop; same scoring rule and seeds for all routes; Q-values of orders that do not fit are -inf and must never be chosen.
- Assumptions: the shop is endless, so the 100-day cut-off is truncation (the last update still looks ahead); demand is stationary; value iteration is given the true P and R.
- Why this split: each route needs different information (simulator / model / experience), so they are separate modules. Sharing the model, scoring and seeds makes differences between routes attributable to the route alone. Choice and update are separated in Q-learning because exploration and learning can fail independently.
