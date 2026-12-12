The core model. Every other part of the project imports from this package. 

The hallway setup comes from D. A. Steines' stochastic-control framework for observational brain-computer interfaces (A Stochastic Control Framework for the Design of Observational Brain-Computer Interfaces Based on Human Error Potentials, M.S. thesis, University of Illinois at Urbana-Champaign, 2011). The exact solver, QMDP, lookahead and the robustness extensions were added for my project.

| File | Description |
|---|---|
| `model.py` | The five-level hallway of grip settings, the actions (open, hold, close), the slip model, the reward, and finite-horizon backward induction for each goal. |
| `belief.py` | The simulated user, who emits noisy error signals, and the Bayes filters for a known noise level, an unknown noise level, and a drifting goal. |
| `policies.py` | Thompson sampling, QMDP and belief-space lookahead, plus an oracle and an "ignore the user" baseline. |
| `optimal.py` | The exact Bayes-optimal solver. Because the belief depends only on a vector of contradiction counts, the belief MDP is finite and can be solved by backward induction. |
| `game.py` | Plays a single game or a batch of games, using common random numbers so that every policy faces the same noise. |
