# Mission 2 submission

- Name: Oscar Pan
- Student ID/email: oscar.pan04@login.cuny.edu
- Section: Week 14 (Lab 12)
- Algorithm: DQN
- Observations: cos_theta, pole_angle, pole_angular_velocity, cart_position
- Actions: -25, 0, 25
- Reward function: 2 x cart position + 1 x pole angular velocity + 2 x alive each step + 1 x pole angle
- Steps balanced: 144
- Mean cart offset: 24.2% of half-track

## Explanations

### Reward

This reward function is designed to have the agent control the cart so that it will remain near the center and an upright pole position. |cart position| to encourage cart position in the center, 2cos(pole angular velocity) to encourage moving the pole in case of extreme counter-balance maneuver (x-direction), alive points for continuous step encouragement, and |cos(pole angle)| to encourage upright pole position.

### Observation

Initially I thought that the cart's position and velocity, and pole's angular position and velocity is important information to allow the agent to ensure near-center cart position and upright and stable pole position. However, I decided to remove the cart's velocity from the observation as I judged this observation is no longer needed in the reward function.

### Action

The left push and right push are needed to move the cart drastically to balance the pole, and the no-action command is needed to apply gentle push to prevent the cart from moving too drastically to overshoot the balance needed for the pole.

### Policy_Map

The agent preferred to have the pole position between +- 10 degrees. Depending on the angular velocity, the agent preferred no force if angular velocity is close to 0 unit, negative force if angular velocity is around -1 unit or less, and positive force if angular velocity is around 1 unit or greater.