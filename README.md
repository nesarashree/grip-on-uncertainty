# errp-hallway-hand

my final project for aa228/cs238 (decision making under uncertainty) at stanford, fall 2026. it won best project :)

the setup: a prosthetic hand has to pick a grip for someone, but the person never says what grip they want. the only feedback is an error-related potential (errp), a brain signal that fires when the machine does something wrong, and decoded errps are noisy. so the hand has to act and figure out what the person wants at the same time.

i model it as a pomdp on a 5-level "hallway" (grip 0/25/50/75/100%). the hidden state is the person's goal grip and every error signal gets flipped with prob ε. the main things i did:

- found a count-based sufficient statistic for the belief so the belief mdp is finite, which gives the **exact bayes-optimal policy** (up to T = 20). then measured thompson sampling, qmdp, lookahead and q-learning against the true optimum instead of just against each other
- tested robustness to asymmetric errp noise (published decoding rates), unknown ε, and a goal that drifts over time
- ran the controller on a mujoco model of the psyonic ability hand. found a failure mode where the hand gets blocked by an object and the errp feedback can't tell, and fixed it with the touch sensors

| free space, goal 75% | bar in the way, goal 100% | bar, with force readout |
|---|---|---|
| ![free](media/hand_free_goal75.gif) | ![bar](media/hand_bar_goal100.gif) | ![force](media/hand_bar_goal100_force.gif) |

right side of each gif is the machine's belief over the person's goal (blue = true goal, which the machine doesn't see). in the middle one the machine gets totally sure the person wants 100%, but the bar stops the fingers at 75% and the person never complains, because "close more" is the right action. the errp judges the action, not the outcome. counting a grip as 100% once the fingertip sensors read > 35 N fixes it (right).

## results

![regret](media/regret.png)

regret over 2000 games (± 95% ci):

| | ε = 0.2, T = 20 | ε = 0.3, T = 20 | ε = 0.3, T = 40 |
|---|---|---|---|
| thompson sampling | 72.0 ± 2.0 | 119.4 ± 2.1 | 163.6 ± 4.3 |
| qmdp | 57.1 ± 2.4 | 91.8 ± 3.0 | 137.6 ± 5.7 |
| 2-step lookahead | 51.5 ± 2.1 | 84.3 ± 2.9 | **112.5 ± 4.8** |
| exact optimum | **48.7** | **83.5** | too big to solve |

- the belief is b(g) ~ r^m_g with r = ε/(1-ε), where m_g counts how many signals contradicted goal g. so you only need the counts, and the belief mdp has 5.7M states at T = 20 (solves in ~1.5 min)
- thompson sampling ends up 30-48% above optimal, qmdp 5-17%, 2-step lookahead within 6%
- q-learning gets to the optimum too: tabular on the counts hits 52.0 vs 51.4 optimal (T = 10, 5e5 episodes), linear belief features get 85.5 vs 83.5 (T = 20)
- qmdp beats thompson on reward but thompson is better at actually identifying the goal. lookahead gets both
- with unknown ε, inferring it jointly with the goal works (0.29 for a true 0.3). assuming ε is small when it isn't barely hurts reward but makes the belief confidently wrong
- drifting goal: a drift-aware filter raises tracking from 67% to 83%
- on the hand: with the bar, goal-100% games end with the right guess every time and the hand never at the goal. with the force readout all 30 closed-loop bar games end at the goal

![hand](media/hand_mismatch.png)

## what's in here

each folder has its own short readme.

```
hallway/       the pomdp, the policies, and the exact optimal solver
experiments/   scripts that produce every number -> results/
hand/          the mujoco ability hand in the loop
results/       saved outputs of every experiment
data/          the hand's measured transition table
media/         gifs and plots for this readme
third_party/   psyonic's ability hand api + mujoco model (mit)
```

## running it

python 3.10+

```bash
pip install -r requirements.txt
python3 experiments/run_experiments.py   # all the hallway stuff, ~20 min
python3 experiments/rl.py                # q-learning
python3 hand/closed_loop_eval.py         # the hand games
```

everything uses 2000 games per setting, seed 0, same random numbers across methods.

## background

this grew out of my honors thesis work in the neural interaction lab (prof. todd coleman), which had the hallway setup and a thompson sampling prototype. the exact optimum, qmdp/lookahead, q-learning, the robustness experiments and the whole hand part were new for this class.

## credits

- psyonic ability hand api + mujoco model: https://github.com/psyonicinc/ability-hand-api (mit), copied into `third_party/psyonic/`, changes listed in its NOTICE.md
- mujoco (todorov et al. 2012)
- i used claude to help write and debug code
