# hallway

the core model. everything else imports from here.

- `model.py` - the 5-tile hallway (grip levels), left/stay/right, slip model, reward, and backward induction for each goal
- `belief.py` - the simulated person (noisy error signals) and the bayes filters: known noise, unknown noise, drifting goal
- `policies.py` - thompson sampling, qmdp, lookahead, plus oracle and ignore-the-person baselines
- `optimal.py` - the exact bayes-optimal solver. the belief only depends on a vector of counts so the belief mdp is finite
- `game.py` - plays one game or 2000, with common random numbers so every policy sees the same noise
