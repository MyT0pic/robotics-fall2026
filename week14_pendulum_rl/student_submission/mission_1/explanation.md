# Mission 1 submission

- Name: Oscar Pan
- Student ID/email: oscar.pan04@login.cuny.edu
- Section: Week 14 (Lab 12)
- Algorithm: Q-learning
- Observations: cos_theta, pole_angle, pole_angular_velocity, cart_position, cart_velocity
- Actions: -25, 0, 25
- Reward function: 2 x cart position + 1 x pole angular velocity + 2 x alive each step + 1 x pole angle
- Steps balanced: 159
- Mean cart offset: 11.0% of half-track

## Explanations

### Reward

This reward function is designed to have the agent control the cart so that it will remain near the center and an upright pole position. |cart position| to encourage cart position in the center, 2cos(pole angular velocity) to encourage moving the pole in case of extreme counter-balance maneuver (x-direction), alive points for continuous step encouragement, and |cos(pole angle)| to encourage upright pole position.

### Observation

Initially I thought that the cart's position and velocity, and pole's angular position and velocity is important information to allow the agent to ensure near-center cart position and upright and stable pole position.

### Action

The left push and right push are needed to move the cart drastically to balance the pole, and the no-action command is needed to apply gentle push to prevent the cart from moving too drastically to overshoot the balance needed for the pole.

### Policy_Map

The agent learned that the pole angle should be near stable position of between -13 degrees to 13 degrees and with an angular velocity of -2 units to 1 unit at least. The most preferred value and state is between 0 to ~13 degrees with 0 to -1 unit of angular velocity. Hence, the agent develops a preference for a slow angular velocity and upright pole position.