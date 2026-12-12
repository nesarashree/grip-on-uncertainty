# experiments

scripts that make every number. outputs go to `results/`.

- `run_experiments.py` - all the hallway experiments. run one with `python3 experiments/run_experiments.py <name>`:
  - `core` - every policy across horizons and noise levels
  - `optimal` - the exact optimum for T = 5, 10, 20
  - `noise` - high noise (eps up to 0.45)
  - `asym` - asymmetric errp noise using published decoding rates
  - `eps` - noise level unknown to the machine
  - `drift` - the person's goal changes over time
  - `hand` - planning with the hand's measured transitions instead of the assumed slip model
- `policy_analysis.py` - follows the optimal policy and checks where each approximate policy disagrees and how much it costs
- `rl.py` - q-learning on the belief mdp (tabular on counts, and linear features)
