
# 📘 Overview

This project uses reinforcement learning, specifically the Q-learning algorithm, to train an intelligent agent to navigate a 21x11 maze. The goal is to find the most efficient path from a starting point (0, 0) to a destination (20, 10) while collecting all five treasures along the way.

The maze has the following key features:

  * **Dimensions**: 21 columns and 11 rows.
  * **Start (S)**: Position (0, 0), which is state 0 in the 1D representation.
  * **Goal (T)**: Position (20, 10), which is state 230.
  * **Walls (X)**: Locations that the agent cannot pass through.
  * **Treasures (O)**: There are five treasures located at specific coordinates.
  * **Path (R)**: The path taken by the agent during an episode.

The primary objective is to reach the destination with the **fewest steps** while collecting the **maximum number of treasures**.

# ⚙️ Training Flow

The agent is trained using the following Q-learning parameters and a custom reward function:

**Q-learning Parameters:**

  * `N_STATES_x = 21`
  * `N_STATES_y = 11`
  * `ACTIONS = ["left", "right", "up", "down"]`
  * `GOAL = 230`
  * `EPSILON = 0.5`: The probability of choosing a random action (exploration).
  * `ALPHA = 0.01`: The learning rate, which determines how much new information overrides old information.
  * `GAMMA = 0.9`: The discount factor, which determines the importance of future rewards.
  * `MAX_EPISODES = 200`: The total number of training episodes.

## Reward System

A custom reward system was implemented to guide the agent's learning process. The rewards are as follows:

  * `REWARD_TOUCH_DESTINATION = 100`: A large positive reward for successfully reaching the goal.
  * `REWARD_TOUCH_SCORE = 1000`: A very large positive reward for finding a treasure. This reward is scaled by `(SCORE)**0.8` to incentivize collecting treasures early.
  * `REWARD_FIND_NEW = 1`: A small positive reward for exploring a new path.
  * `REWARD_GO_ALREADY = -70`: A penalty for revisiting a previously explored state within the same episode.
  * `REWARD_TOUCH_WALL = -80000000000000000000`: An extremely large negative penalty for hitting a wall, making it a highly undesirable action.
  * `WANERING_REWAED = -100`: A penalty for "wandering" or moving back and forth between the same two states for more than three steps. This encourages the agent to make meaningful progress.

The training process is detailed in the `rl()` function, where the Q-table is built and updated over `MAX_EPISODES`. The agent's actions are chosen based on the `choose_action()` function, which balances exploration and exploitation using the `EPSILON` parameter.

# 📊 Results

After training for 200 episodes, the `info_list` provides a summary of the performance for each episode, showing the number of steps taken, the number of treasures collected, and the total reward.

Below is an example of the best training result, which demonstrates an optimal path found by the agent:

> **Best Training Result:** `第175次 步數：334 找到的寶藏數:4 Reward值-8562.241055106262`

This result indicates that in episode 175, the agent reached the goal in 334 steps and collected 4 treasures.

## Trained Q-table

The final trained Q-table shows the learned Q-values for each state-action pair. These values represent the expected future reward for taking a specific action in a given state. The table below shows a partial view of the final Q-table.

```
(built-in function all,              left       right            up        down
0   -1.569108e+19  -21.869492 -1.484977e+19  -23.602841
1   -4.010231e+01  -16.767238 -3.350535e+01  -37.796367
2   -7.684642e+01  -10.267126 -2.717863e+01  -28.207073
...
227  0.000000e+00   40.657909  0.000000e+00    0.000000
228  4.410737e+02    3.206468 -1.497554e+01    3.970385
229  0.000000e+00    0.000000  0.000000e+00    0.000000
230  0.000000e+00    0.000000  0.000000e+00    0.000000)
```

The Q-table values for wall locations and dead ends are close to zero or highly negative, reflecting the penalty for invalid moves. Positive values for specific actions in certain states indicate a learned preference for those actions, such as moving towards the goal or a treasure.
