# hand

Runs the controller on a MuJoCo simulation of the PSYONIC Ability Hand. The next grip level is read from the simulated hand rather than drawn from the slip model, so physical effects such as an object blocking the fingers change the outcome.

| File | Description |
|---|---|
| `hand_sim.py` | Maps grip levels to finger joint angles, reads the achieved grip back (from joint angles alone or with fingertip force), and plays a closed-loop game. |
| `measure_transitions.py` | Measures the hand's transition table and saves it to `data/hand_transitions.json`. |
| `closed_loop_eval.py` | Runs closed-loop games for every goal, in free space and with a blocking bar, and saves `results/hand_closed_loop.json`. |
| `record.py` | Records a game as an animated GIF in `media/`. |

These scripts require the `mujoco` package.
