# results

Saved outputs of every experiment, so results can be inspected without rerunning the code. Regret values are means over 2000 games with 95% confidence intervals.

| File | Contents |
|---|---|
| `core.json` | Every policy across horizons and noise levels. |
| `optimal.json` | Exact optimal regret, number of belief states, and solve time. |
| `high_noise.json` | The exact optimum and each policy at high noise levels. |
| `asymmetric.json` | Results under asymmetric ErrP noise. |
| `unknown_eps.json` | A known noise level compared with a wrongly assumed one and one inferred online. |
| `drift.json` | Results with a drifting goal. |
| `policy_analysis.json` | Where each approximate policy departs from the optimum, and the cost of each departure. |
| `rl.json` | Q-learning learning curves. |
| `hand_mismatch.json` | Planning with the hand's measured transitions. |
| `hand_closed_loop.json` | Closed-loop games on the simulated hand. |
| `hand_*_goal*.json` | Step-by-step logs of the games recorded with `hand/record.py`. |
