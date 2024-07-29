#### Short Term:
Environment:

- create display where sun provides input energy for grass and register input energy

- create non-transparent walls in the gridworld, where agents can hide behind

- create possibilities to move walls in cooperation with multiple agents; expand action space

- create possibilities to defend for agents (other than trying to escape); cannot be eaten when grouped together?

- create reward structure with both individual and shared rewards: Combination of Individual and Shared Rewards: A hybrid approach where agents receive a combination of individual and shared rewards, encouraging both competition and cooperation.
Example: In a sports game simulation, players might receive individual rewards for their personal performance (e.g., scoring goals) and shared rewards for team performance (e.g., winning the game).

- ~~Implement a 'fertile strip' where grass can grow. This strip is possibly squared with changing dimensions and changing position in the gridworld. The changes can occur randomly at runtime but not too often, acting as a regime shift.~~

- ~~Implement own energy into observation. Because Prey don't know it's energy it probably takes often a decision of certain death and eating grass because its likely probabilisticly beneficial (it has a high chance of reproduction) to do so. This can be accomplished by changing the observation space of the prey channel (or all channels). Instead of ones and zeros the ones need to be exchanged with the energy number of the agent.~~ max_speed depending on energy?  speed (number of grid cells in one step? ) a choice? Heavier penalty on moving, incentivizes not moving, giving others a chance to move faster (at a cost). Limit max_energy? Only eat when necessary, save energy otherwise? Avoidance behavior if fully energized? Limited age? Higher probability dying when agents get older? 
-  Graphically make agent size in grid dependent on energy level?
- Switch colors when it can reproduce in grid?
- If agents see eachother's energy perhaps implement a (small) change of dying for a predator attacking a prey, maybe that will prevent the predator from attacking? Maybe even fully dependant on energy differences?

- Since reusing "dead" agents is probably flawed, implement a version without reusing? Perhaps evaluate the two versions. Not reusing agents could be very computationally intensive. tuple sampling by a new agent (S,A,R,S') are not depending on past (cumulative) rewards? Find out how sampling works in sb3. 
- fluctuate energy_per_step_grass to simulate better weather conditions an sunshine. See how the system adapts to these fluctuations

- cleanup

- Logging video's or images via tensorboard callback. https://stable-baselines3.readthedocs.io/en/master/guide/tensorboard.html

- Separate movement action [0,1, 3,4] from non-movement [2]. Last only homeostatic energy. separate step_energy and move_energy?

- Grass agents are clustered instead of randomly distributed? Other grass reproduction mechanism?

- measure system energy "in" and effectiveness. This need full transerability of energy (+ maybe some "leakage")

- test if ray rllib new stack, has a protocol for classin etc and better scalability and project this to the PPG-project


#### Long Term:
1. Construct an easy out-of-the-box running example: python train.py and python evaluate.py, or a pre-trained program.
2. Create starter Notebook or Colab 
3. ~~Badges in readme~~


