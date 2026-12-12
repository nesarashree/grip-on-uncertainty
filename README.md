# A Grip on Uncertainty: Exact Belief-Space Planning from Error-Related Potentials, with Tactile Feedback for Prosthetic Control

This is my final project for **AA228/CS238: Decision Making Under Uncertainty** at Stanford University, for which I was honored to receive the **Best Paper Award (Fall 2026)**. I looked at how a prosthetic hand could figure out what grip someone wants using only noisy brain error signals, toward my Honors Thesis in the Neural Interaction Lab.

Everything needed to reproduce the results is provided in this repo. Please reach out with any feedback!

<p align="center"><img src="media/closed_loop.svg" alt="The closed control loop on the simulated hand" width="600"></p>

<p align="center"><small><i>The hand picks an action aₜ from its belief bₜ(g) about the user's goal grip g and reads the resulting grip sₜ₊₁. A simulated user sends a noisy error signal eₜ when the move is wrong, updating the belief.</i></small></p>

<img src="media/hand_filmstrip.svg" alt="Closed-loop games on the simulated Ability Hand with a bar blocking the fingers" width="100%">

<p align="center"><small><i>Closed-loop games on the simulated Ability Hand, with a bar blocking the fingers and a goal grip of 100%. (a) With finger-angle readout. (b) With fingertip force sensing. </i></small></p>

## Contributions

- **An exact Bayes-optimal policy.** The belief depends only on a vector of counts, which makes the belief MDP finite and solvable exactly for horizons up to T = 20. This lets me measure Thompson sampling, QMDP, belief-space lookahead and Q-learning against the true optimum rather than against each other.
- **Robustness tests** under asymmetric ErrP noise (using published decoding rates), an unknown noise level, and a goal that drifts over time.
- **A simulated prosthetic hand.** I run the controller on a MuJoCo model of the PSYONIC Ability Hand and identify a failure mode of ErrP-only feedback, which fingertip force sensing resolves.

Against the exact optimum, Thompson sampling incurs up to 48% more regret and QMDP up to 17%, while two-step lookahead stays within 6%. On the hand, fingertip force sensing fixes a failure that error signals alone cannot detect.

## Paper

**[Read the full paper! (PDF)](paper.pdf)**

<a href="paper.pdf"><img src="media/paper_preview.svg" alt="First page of the paper" width="100%"></a>

<small>**Keywords:** brain-computer interfaces, error-related potentials, POMDP, Bayes-optimal planning, belief-space planning, Thompson sampling, QMDP, reinforcement learning, prosthetic control, tactile feedback, MuJoCo</small>

## Running the code

Requires Python 3.10 or later.

```bash
pip install -r requirements.txt
python3 experiments/run_experiments.py   # all hallway experiments, about 20 minutes
python3 experiments/rl.py                # Q-learning
python3 hand/closed_loop_eval.py         # closed-loop games on the simulated hand
```

Every experiment uses 2000 games per setting with seed 0, and every method sees the same random draws, so differences between methods are not due to noise.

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

## Background

This project extends my honors thesis work in the Neural Interaction Lab (Prof. Todd Coleman), which provided the hallway setup and a Thompson sampling prototype. The exact optimal solver, QMDP and lookahead, Q-learning, the robustness experiments, and the hand application were developed for this course.

## Acknowledgments

- PSYONIC Ability Hand API and MuJoCo model: [psyonicinc/ability-hand-api](https://github.com/psyonicinc/ability-hand-api) (MIT license). The parts used are included in `third_party/psyonic/`, with my changes listed in its `NOTICE.md`.
- MuJoCo physics engine (Todorov, Erez and Tassa, 2012).
- Claude (Anthropic) assisted with writing and debugging code.
