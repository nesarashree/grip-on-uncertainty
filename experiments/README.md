# experiments

Scripts that produce every result in the project. Outputs are written to `results/`.

| File | Description |
|---|---|
| `run_experiments.py` | All hallway experiments. Run a single one with `python3 experiments/run_experiments.py <name>` (see below). |
| `policy_analysis.py` | Follows the optimal policy and records where each approximate policy would act differently, and how much value that costs. |
| `rl.py` | Q-learning on the belief MDP, with a tabular version on the count statistic and a version using linear belief features. |

Experiments available in `run_experiments.py`:

| Name | What it measures |
|---|---|
| `core` | Every policy across horizons and noise levels. |
| `optimal` | The exact optimum for T = 5, 10 and 20. |
| `noise` | Performance at high noise levels (ε up to 0.45). |
| `asym` | Asymmetric ErrP noise, using published miss and false-alarm rates. |
| `eps` | A noise level that is unknown to the controller. |
| `drift` | A user whose goal changes over time. |
| `hand` | Planning with the hand's measured transitions instead of the assumed slip model. |
