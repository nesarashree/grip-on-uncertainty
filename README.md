# A Grip on Uncertainty: Exact Belief-Space Planning from Error-Related Potentials, with Tactile Feedback for Prosthetic Control

This is my final project for **AA228/CS238: Decision Making Under Uncertainty** at Stanford University, for which I was honored to receive the **Best Paper Award (Fall 2026)**. I looked at how a prosthetic hand could figure out what grip someone wants using only noisy brain error signals, toward my Honors Thesis in the Neural Interaction Lab.

Everything needed to reproduce the results is provided in this repo. Please reach out with any feedback!

<p align="center"><img src="media/closed_loop.svg" alt="The closed control loop on the simulated hand" width="600"></p>

<p align="center"><small><i><b>Fig. 5.</b> The hand picks an action aₜ from its belief bₜ(g) about the user's goal grip g and reads the resulting grip sₜ₊₁. A simulated user sends a noisy error signal eₜ when the move is wrong, updating the belief.</i></small></p>

## Contributions

- **An exact Bayes-optimal policy.** The belief depends only on a vector of counts, which makes the belief MDP finite and solvable exactly for horizons up to T = 20. This lets me measure Thompson sampling, QMDP, belief-space lookahead and Q-learning against the true optimum rather than against each other.
- **Robustness tests** under asymmetric ErrP noise (using published decoding rates), an unknown noise level, and a goal that drifts over time.
- **A simulated prosthetic hand.** I run the controller on a MuJoCo model of the PSYONIC Ability Hand and identify a failure mode of ErrP-only feedback, which fingertip force sensing resolves.

I found an exact solution to an intent-inference problem for brain-controlled prosthetics and used it to show how far common approximations fall from optimal. On a simulated hand, I found that error signals alone can't detect a failed grasp: ErrPs tell us what the user wants, but touch sensing is needed to tell whether the hand achieved it, so a reliable prosthesis likely needs both.

<img src="media/hand_filmstrip.svg" alt="Closed-loop games on the simulated Ability Hand with a bar blocking the fingers" width="100%">

<p align="center"><small><i> <b>Fig. 6.</b> Closed-loop games on the simulated Ability Hand, with a bar blocking the fingers and a goal grip of 100%. (a) With finger-angle readout. (b) With fingertip force sensing. </i></small></p>

## Paper (PDF)

<a href="paper.pdf"><img src="media/paper_preview.svg" alt="First page of the paper" width="100%"></a>

<small>**Keywords:** brain-computer interfaces, error-related potentials, POMDP, Bayes-optimal planning, belief-space planning, Thompson sampling, QMDP, reinforcement learning, prosthetic control, tactile feedback, MuJoCo</small>

## Running the code

Requires Python 3.10 or later. See requirements.

```bash
pip install -r requirements.txt
python3 experiments/run_experiments.py   # all hallway experiments, about 20 minutes
python3 experiments/rl.py                # Q-learning
python3 hand/closed_loop_eval.py         # closed-loop games on the simulated hand
```

Every experiment uses 2000 games per setting with seed 0, and every method sees the same random draws, so differences between methods are not due to noise.

## Repository layout

Each folder contains a short README describing its files! Here's the breakdown:

```
hallway/       POMDP model, policies, and the exact optimal solver
experiments/   scripts that produce every result in results/
hand/          the MuJoCo Ability Hand in the control loop
results/       saved outputs of every experiment
data/          the hand's measured transition table
paper.pdf      my final paper (linked above)
media/         for this README
third_party/   PSYONIC's Ability Hand API and MuJoCo model (MIT license)
```

## Acknowledgments

- PSYONIC Ability Hand API and MuJoCo model: [psyonicinc/ability-hand-api](https://github.com/psyonicinc/ability-hand-api) (MIT license). The parts used are included in `third_party/psyonic/`, with my changes listed in its `NOTICE.md`.
- MuJoCo physics engine (Todorov, Erez and Tassa, 2012).
- Claude (Anthropic) assisted with writing and debugging code.
- The CS 238 teaching team, Prof. Kochenderfer, and Prof. Coleman for their guidance and feedback throughout.
