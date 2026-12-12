# hand

runs the controller on the psyonic ability hand in mujoco. the next grip level comes from the simulated hand, not the slip model, so things like a bar blocking the fingers actually matter.

- `hand_sim.py` - maps grip levels to finger angles, reads the grip back (from angle, or angle + fingertip force), plays a closed-loop game
- `measure_transitions.py` - measures the hand's transition table -> `data/hand_transitions.json`
- `closed_loop_eval.py` - closed-loop games for every goal, in free space and with the bar -> `results/hand_closed_loop.json`
- `record.py` - records a game as a gif -> `media/`

needs `mujoco` installed.
