# Inferring Intent from Error Signals on a Prosthetic Hand

Final project for AA228/CS238, Decision Making under Uncertainty (Stanford, Fall 2026). **Winner of the Best Project award.**

A prosthetic hand has to choose a grip for its user, but the user never states which grip they want. The only feedback is an error-related potential (ErrP): a brain signal that appears when the machine does something the user did not intend. Decoded ErrPs are noisy, so the hand has to act and infer the user's intent at the same time.

I model this as a POMDP on a five-level "hallway" of grip settings (0, 25, 50, 75 and 100%). The hidden state is the user's goal grip, and each error signal is flipped with probability ε. The project makes three contributions:

- **An exact Bayes-optimal policy.** The belief depends only on a vector of counts, which makes the belief MDP finite and solvable exactly for horizons up to T = 20. This lets me measure Thompson sampling, QMDP, belief-space lookahead and Q-learning against the true optimum rather than against each other.
- **Robustness tests** under asymmetric ErrP noise (using published decoding rates), an unknown noise level, and a goal that drifts over time.
- **A simulated prosthetic hand.** I run the controller on a MuJoCo model of the PSYONIC Ability Hand and identify a failure mode of ErrP-only feedback, which fingertip force sensing resolves.

| Free space, goal 75% | Bar blocking the fingers, goal 100% | Bar, with force readout |
|---|---|---|
| ![free](media/hand_free_goal75.gif) | ![bar](media/hand_bar_goal100.gif) | ![force](media/hand_bar_goal100_force.gif) |

The right half of each animation shows the machine's belief over the user's goal; the true goal, which the machine never observes, is shown in blue. In the middle animation, the machine becomes certain that the user wants a 100% grip, but the bar stops the fingers at 75%. The user never signals an error, because "close more" is the correct action. ErrPs judge actions, not outcomes, so they cannot report a grasp that failed. Treating the grip as 100% once the fingertip sensors read more than 35 N restores the missing outcome information (right).

## Results

![Regret of each policy versus horizon and noise level](media/regret.png)

Regret over 2000 games (mean ± 95% confidence interval):

| Policy | ε = 0.2, T = 20 | ε = 0.3, T = 20 | ε = 0.3, T = 40 |
|---|---|---|---|
| Thompson sampling | 72.0 ± 2.0 | 119.4 ± 2.1 | 163.6 ± 4.3 |
| QMDP | 57.1 ± 2.4 | 91.8 ± 3.0 | 137.6 ± 5.7 |
| Two-step lookahead | 51.5 ± 2.1 | 84.3 ± 2.9 | **112.5 ± 4.8** |
| Exact optimum | **48.7** | **83.5** | intractable |

- **Exact solution.** The belief has the form b(g) ∝ r^(m_g), where r = ε/(1−ε) and m_g counts the signals that contradicted goal g. The counts are therefore a sufficient statistic. At T = 20 the belief MDP has 5.7 million states and solves in about 1.5 minutes.
- **Optimality gaps.** Thompson sampling incurs 30–48% more regret than the optimum, QMDP 5–17%, and two-step lookahead stays within 6%.
- **Reinforcement learning.** Q-learning approaches the optimum: tabular Q-learning on the counts reaches 52.0 against an optimal 51.4 (T = 10, 5×10⁵ episodes), and linear belief features reach 85.5 against 83.5 (T = 20).
- **Reward versus identification.** QMDP earns more reward than Thompson sampling, but Thompson sampling identifies the goal more reliably. Lookahead does well on both.
- **Unknown noise level.** Inferring ε jointly with the goal recovers it accurately (0.29 for a true value of 0.3). Wrongly assuming a low ε barely changes reward but leaves the belief confidently wrong.
- **Drifting goal.** A drift-aware filter raises goal tracking from 67% to 83%.
- **Hand.** With the bar in place, every 100%-goal game ends with the correct belief but the hand never reaches the goal. With the force readout, all 30 closed-loop bar games end at the goal.

![Percentage of steps at the goal grip on the simulated hand](media/hand_mismatch.png)

## Repository layout

Each folder contains a short README describing its files.

```
hallway/       POMDP model, policies, and the exact optimal solver
experiments/   scripts that produce every result in results/
hand/          the MuJoCo Ability Hand in the control loop
results/       saved outputs of every experiment
data/          the hand's measured transition table
media/         animations and plots used in this README
third_party/   PSYONIC's Ability Hand API and MuJoCo model (MIT license)
```

## Running the code

Requires Python 3.10 or later.

```bash
pip install -r requirements.txt
python3 experiments/run_experiments.py   # all hallway experiments, about 20 minutes
python3 experiments/rl.py                # Q-learning
python3 hand/closed_loop_eval.py         # closed-loop games on the simulated hand
```

Every experiment uses 2000 games per setting with seed 0, and every method sees the same random draws (common random numbers), so differences between methods are not due to noise.

## Background

This project extends my honors thesis work in the Neural Interaction Lab (Prof. Todd Coleman), which provided the hallway setup and a Thompson sampling prototype. The exact optimal solver, QMDP and lookahead, Q-learning, the robustness experiments, and the hand application were developed for this course.

## Acknowledgments

- PSYONIC Ability Hand API and MuJoCo model: [psyonicinc/ability-hand-api](https://github.com/psyonicinc/ability-hand-api) (MIT license). The parts used are included in `third_party/psyonic/`, with my changes listed in its `NOTICE.md`.
- MuJoCo physics engine (Todorov, Erez and Tassa, 2012).
- Claude (Anthropic) assisted with writing and debugging code.
