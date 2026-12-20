# Mission 3 submission

- Name: Oscar Pan
- Student ID/email: oscar.pan04@login.cuny.edu
- Section: Week 14 (Lab 12)
- Algorithm: Q-learning
- Observations: animal_distance, cart_position, pole_angle, pole_angular_velocity, cos_theta, cart_velocity
- Actions: -25, 0, 25
- Reward function: 2 x cart position + 1 x pole angular velocity + 2 x alive each step + 1 x pole angle
- Steps balanced: 126
- Mean cart offset: 33.6% of half-track

## Explanations

### Reward

The reward function is missing and not displayed for me. Even then, based on the same reward function from the previous mission, I would add a penalty or reduced reward based on the cart's position from the animal and the cart's velocity when it's too fast in either direction.

### Observation

Cart's position and distance from the animal to needed to gauge the distance between them alongside the velocity of the cart to predict the time needed to make safe decision. Pole's angular position, angular velocity, and cos(theta) are needed to help agent's decision for balancing the pole.

### Action

The left push and right push are needed to move the cart drastically to balance the pole, and the no-action command is needed to apply gentle push to prevent the cart from moving too drastically to overshoot the balance needed for the pole. The reward function will be designed to disincentivize the cart from approaching the animal.

### Policy_Map

The agent learned to exert negative force most of the time and based on the states, the agent prefers the state where the angular position is between 0 to ~13 degrees rather than ~-13 to 0 degrees. Most notably though, the agent predicted its state when the angular velocity to be more than 1 unit to be very undesirable which is unlike the previous 2 missions.