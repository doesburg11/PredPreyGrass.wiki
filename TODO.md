#### Short Term:
Environment:
- set reproduction treshold higher for agents in order that the choice for Prey to eat above getting eaten is less obvious. Prey already after eating two grass agents can reproduce, so they take the chance even if getting eaten is obvious. 

- Logging video's or images via tensorboard callback. https://stable-baselines3.readthedocs.io/en/master/guide/tensorboard.html

- Implement environment with SuperSuit's black death. Black death finds observations from reset/step and zeros all other (non-active) observations. It likely extracts the non-active observations from the observation space.

- Separate movement action [0,1, 3,4] from non-movement [2]. Last only homeostatic energy. separate step_energy and move_energy?

- Implement own energy into observation? Because Prey don't know it's energy it probably takes often a decision of certain death and eating grass because its likely probabilisticly beneficial (it has a high chance of reproduction) to do so.

- Since reusing "dead" agents is probably flawed, implement a version without reusing? Perhaps evaluate the two versions. Not reusing agents could be very computationally intensive. tuple sampling by a new agent (S,A,R,S') are not depending on past (cumulative) rewards? Find out how sampling works in sb3. 

- higher probability dying when agents get older? 

- Grass agents are clustered instead of randomly distributed? Other grass reproduction mechanism?

- Own energy in observation? max_speed depending on energy?  speed (number of gird cells in one step? ) a choice? Heavier penalty on moving, incentivizes not moving, giving others a chance to move faster (at a cost). Limit max_energy? Only eat when necessary, save energy otherwise? Avoidance behavior if fully energized? Limited age?

- measure system energy "in" and effectiveness


#### Long Term:
1. Construct an easy out-of-the-box running example: python train.py and python evaluate.py, or a pre-trained program.
2. Create starter Notebook or Colab 
3. Badges in readme


