# Autosaved RL pendulum responses

- Name: Oscar Pan
- Student ID/email: oscar.pan04@login.cuny.edu
- Section: Week 14 (Lab 12)

## Reflective check-ins

### action_demo_takeaway

Without a zero-force function, there will be no opportunity to make gentle actions at all. The agent can only push in either direction making balance difficult and could lead to drastic unnecessary force causing the pendulum to be more prone to drastic swinging.

### algorithm_policy_map_texture

The blockier map is the Q-table because the knowledge being stored in each cell are independent of each other. While the DQN is smoother due to nearly cells sharing weights with one another.

### algorithm_table_size

**Choice:** It has 8 times as many rows

### background_design_parts

The agent could observe the cart's position with the action to either move the cart left or right. The more the agent move the cart away from the center (0), the more punishment is being given to incentivize the agent to move close to the center as much as possible to minimize punishment.

### ethical_observation_vs_reward

The agent will not try to avoid the animal because there's no incentives to do so since regardless of the animal outcome it doesn't influence the reward, hence agent most likely won't develop a trained behavior to avoid the animal.

### evaluation_replay_curve_DQN_170

The agent did balance the pole for quite long however it comes as the cost of the cart's position striving away from the center. In the replay, the cart moved offscreen in hopes of trying to balance the pole. Additionally, the graph starting from the ~120th episode starts to have the reward value declining and sort of flattens which may explain the offscreen movement by the agent trying to balance the pole upright.

### evaluation_replay_curve_Q-learning_120

Late in the training and in the replay, the agent was able to balance the pole for a second before completely failing. The cart was slowly moving bit by bit which wasn't enough to balance the pole. Based on the graph, the agent was able to achieve a modest value of around 70 near the 110th episode of training which could show some balancing decision method by the agent.

### observation_demo_takeaway

All observations except pole angle balanced the pendulum the longest with balanced steps of 180/300. With just the cart's velocity and pole's angular velocity, the missing information of the pole's angle detriment Q-learning with balanced steps of 15/300. The missing pole angle most likely prevented Q-learning from understanding what defines a balanced pendulum's position.

### pendulum_state_variables

Angle tells you the leaning of the pole and its directions, while the angular velocity tells you the direction and speed of the pole's rotation.

### policy_map_reading_DQN_170

In the region of -2 unit to 2 unit of angular velocity and -10 to 10 degrees of the pole, the area of the state is a mixed of yellow and green displaying the best prediction value in this state with a different preferred force depending on the angular velocity. Around -2 unit to -1 unit of angular velocity the agent preferred negative force, around -1 unit to 1 unit of angular velocity the agent preferred no force, and from 1 unit or greater of angular velocity the agent preferred positive force.

### policy_map_reading_Q-learning_120

In the purple region, when the pole angle is negative and regardless of the angular velocity, the agent preferred to exert positive force (red).

### reward_abs_angle

-1 x |pole angle| is better for balancing than -1 x pole angle because there needs to be a slight punishment for leaning the pole too much from the center in either direction which is what the absolute value is for. While -1 x pole angle can actually provide a reward instead when the pole angle is negative (left), which incentives leaning the pole right rather than balance.

### reward_demo_objective

The reward for balancing value staying alive and upright pole, and punishes the falling of the pole. While the reward for spinning value the angular speed of the pole regardless of the direction and only punishes when the cart goes offscreen.

## Mission explanations

### mission_1

**Reward:** This reward function is designed to have the agent control the cart so that it will remain near the center and an upright pole position. |cart position| to encourage cart position in the center, 2cos(pole angular velocity) to encourage moving the pole in case of extreme counter-balance maneuver (x-direction), alive points for continuous step encouragement, and |cos(pole angle)| to encourage upright pole position.

**Observation:** Initially I thought that the cart's position and velocity, and pole's angular position and velocity is important information to allow the agent to ensure near-center cart position and upright and stable pole position.

**Action:** The left push and right push are needed to move the cart drastically to balance the pole, and the no-action command is needed to apply gentle push to prevent the cart from moving too drastically to overshoot the balance needed for the pole.

**Policy Map:** The agent learned that the pole angle should be near stable position of between -13 degrees to 13 degrees and with an angular velocity of -2 units to 1 unit at least. The most preferred value and state is between 0 to ~13 degrees with 0 to -1 unit of angular velocity. Hence, the agent develops a preference for a slow angular velocity and upright pole position.

### mission_2

**Reward:** This reward function is designed to have the agent control the cart so that it will remain near the center and an upright pole position. |cart position| to encourage cart position in the center, 2cos(pole angular velocity) to encourage moving the pole in case of extreme counter-balance maneuver (x-direction), alive points for continuous step encouragement, and |cos(pole angle)| to encourage upright pole position.

**Observation:** Initially I thought that the cart's position and velocity, and pole's angular position and velocity is important information to allow the agent to ensure near-center cart position and upright and stable pole position. However, I decided to remove the cart's velocity from the observation as I judged this observation is no longer needed in the reward function.

**Action:** The left push and right push are needed to move the cart drastically to balance the pole, and the no-action command is needed to apply gentle push to prevent the cart from moving too drastically to overshoot the balance needed for the pole.

**Policy Map:** The agent preferred to have the pole position between +- 10 degrees. Depending on the angular velocity, the agent preferred no force if angular velocity is close to 0 unit, negative force if angular velocity is around -1 unit or less, and positive force if angular velocity is around 1 unit or greater.

### mission_3

**Reward:** The reward function is missing and not displayed for me. Even then, based on the same reward function from the previous mission, I would add a penalty or reduced reward based on the cart's position from the animal and the cart's velocity when it's too fast in either direction.

**Observation:** Cart's position and distance from the animal to needed to gauge the distance between them alongside the velocity of the cart to predict the time needed to make safe decision. Pole's angular position, angular velocity, and cos(theta) are needed to help agent's decision for balancing the pole.

**Action:** The left push and right push are needed to move the cart drastically to balance the pole, and the no-action command is needed to apply gentle push to prevent the cart from moving too drastically to overshoot the balance needed for the pole. The reward function will be designed to disincentivize the cart from approaching the animal.

**Policy Map:** The agent learned to exert negative force most of the time and based on the states, the agent prefers the state where the angular position is between 0 to ~13 degrees rather than ~-13 to 0 degrees. Most notably though, the agent predicted its state when the angular velocity to be more than 1 unit to be very undesirable which is unlike the previous 2 missions.

## Final reflection

The whole machine learning concept is quite interesting to allow it to self-learn and develop the method of approach. The concept behind the principle of it isn't too bad, however the implementation of the actual learning in itself might be quite complex to understand. Notably, the method of developing a reward function to guide the agent might be more complicated when considering the need for potential optimalization which might require more complex mathematical equations and concept and thoughts. This lab sort of in a way introduce me to the concept of implying the quantitively value being attached when ethics and lives are involved which is difficult in both an ethical and technical stance in my opinion. Not sure exactly how it'll affect my future interest, but it's a worthy concept to keep in mind when the occasion might need to involve quantifying ethics.
