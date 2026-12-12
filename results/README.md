# results

saved outputs, so you can check numbers without rerunning anything. all regrets are means over 2000 games with 95% confidence intervals.

- `core.json` - every policy across horizons and noise levels
- `optimal.json` - exact optimal regret, number of belief states, solve time
- `high_noise.json` - exact optimum and policies at high noise
- `asymmetric.json` - asymmetric errp noise
- `unknown_eps.json` - noise known vs wrongly assumed vs inferred
- `drift.json` - drifting goal
- `policy_analysis.json` - where each policy disagrees with the optimum
- `rl.json` - q-learning learning curves
- `hand_mismatch.json` - planning with the hand's measured transitions
- `hand_closed_loop.json` - closed-loop games on the hand
- `hand_*_goal*.json` - logs of the recorded gif games
