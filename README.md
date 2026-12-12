# A Grip on Uncertainty: Exact Belief-Space Planning from Error-Related Potentials, with Tactile Feedback for Prosthetic Control

This is my final project for **AA228/CS238: Decision Making Under Uncertainty** at Stanford University, for which I was honored to receive the **Best Paper Award (Fall 2026**). I looked at how a prosthetic hand could figure out what grip someone wants using only noisy brain error signals — a step toward my Honors Thesis in the Neural Interaction Lab. 

Everything needed to reproduce the results is provided in this repo. Please reach out with any feedback!

## Abstract

A passive brain–computer interface (BCI) for prosthetic control must infer a user's intended grip without explicit commands, learning instead from noisy error-related potentials (ErrPs) evoked when its actions are unwanted. I formulate this problem as a partially observable Markov decision process (POMDP) over five grip levels, with the intended grip as a hidden state and ErrPs as noisy observations. I derive an exact integer-valued representation of the belief state that counts the accumulated evidence against each candidate goal. This enables exactly optimal planning over horizons up to 20 steps, solving up to 5.7 million reachable belief states in under 90 seconds. Against this optimum, Thompson sampling incurs up to 48% greater regret and QMDP up to 17%, while two-step belief-state lookahead remains within 6% of optimal. Q-learning trained on simulated episodes also recovers near-optimal behavior, showing that effective information-seeking policies can be learned without access to the optimal policy. These findings persist under asymmetric ErrP decoding rates, unknown observation noise, and drifting user goals.

I then evaluate the controller in a MuJoCo simulation of the PSYONIC Ability Hand, revealing a fundamental limitation of ErrP-only feedback. When an object obstructs finger closure, the controller's belief converges to the intended grip although the hand cannot achieve it: because ErrPs evaluate actions rather than their physical outcomes, they cannot distinguish a failed grasp from a successful one. Incorporating tactile contact measurements resolves this ambiguity and restores goal attainment in all simulated trials. Reliable prosthetic control therefore requires both intent inference and physical outcome feedback.

<p align="center"><img src="media/closed_loop.svg" alt="The closed control loop on the simulated hand" width="600"></p>

<p align="center"><small><i>The hand picks an action aₜ from its belief bₜ(g) about the user's goal grip g and reads the resulting grip sₜ₊₁. A simulated user sends a noisy error signal eₜ when the move is wrong, updating the belief.</i></small></p>

**Keywords:** brain-computer interfaces, error-related potentials, POMDP, Bayes-optimal planning, belief-space planning, Thompson sampling, QMDP, reinforcement learning, prosthetic control, tactile feedback, MuJoCo

## Contributions

- **An exact Bayes-optimal policy.** The belief depends only on a vector of counts, which makes the belief MDP finite and solvable exactly for horizons up to T = 20. This lets me measure Thompson sampling, QMDP, belief-space lookahead and Q-learning against the true optimum rather than against each other.
- **Robustness tests** under asymmetric ErrP noise (using published decoding rates), an unknown noise level, and a goal that drifts over time.
- **A simulated prosthetic hand.** I run the controller on a MuJoCo model of the PSYONIC Ability Hand and identify a failure mode of ErrP-only feedback, which fingertip force sensing resolves.

<img src="media/hand_filmstrip.svg" alt="Closed-loop games on the simulated Ability Hand with a bar blocking the fingers" width="100%">

<p align="center"><small><i>Closed-loop games on the simulated Ability Hand, with a bar blocking the fingers and a goal grip of 100%. (a) With finger-angle readout. (b) With fingertip force sensing. </i></small></p>

## Paper

**[Read the full paper! (PDF)](paper.pdf)**

<a href="paper.pdf"><img src="media/paper_preview.svg" alt="First page of the paper" width="100%"></a>

## Results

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
- **Hand.** When a bar blocks the fingers, every 100%-goal game ends with the correct belief, but the hand never reaches the goal. The user never signals an error, because "close more" is the correct action: ErrPs judge actions, not outcomes, so they cannot report a failed grasp. Treating the grip as 100% once the fingertip sensors read more than 35 N fixes this, and all 30 closed-loop bar games then end at the goal.

## Repository layout

Each folder contains a short README describing its files.

```
hallway/       POMDP model, policies, and the exact optimal solver
experiments/   scripts that produce every result in results/
hand/          the MuJoCo Ability Hand in the control loop
results/       saved outputs of every experiment
data/          the hand's measured transition table
paper.pdf      the final paper
media/         figures and the paper preview used in this README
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
