#### Short Term:
Environment:

- Logging video's or images via tensorboard callback. https://stable-baselines3.readthedocs.io/en/master/guide/tensorboard.html

- Separate energy steps from energy step rewards, also separate movement  action [0,1, 3,4] from non movement [2]. Last only homeostatic energy. ~~Ultimately use only reproduction rewards as sparse rewards and set reward_steps to zero. See if it still leads to the same behavior.~~

- Since reusing "dead" agents is probably flawed, implement a version without reusing? Perhaps evaluate the two versions. Not reusing agents could be very computationally intensive. tuple sampling by a new agent (S,A,R,S') are not depending on past (cumulative) rewards? Find out how sampling works in sb3. ~~Implement callback logger.~~

- ~~Implement age and death by age~~, higher probability dying when agents get older? 

- Grass agents are clustered instead of randomly distributed? Other grass reproduction mechanism?

- Own energy in observation? max_speed depending on energy?  speed (number of gird cells in one step? ) a choice? Heavier penalty on moving, incentivizes not moving, giving others a chance to move faster (at a cost). Limit max_energy? Only eat when necessary, save energy otherwise? Avoidance behavior if fully energized? Limited age?

- ~~Implement metric: len_per_episode for tracking success of ecosystem. Probably in Tensorboard? (Despite that EvalCallBack does not work with non-gymnasium env) length episode in evaluate files max_len/min_len? also detect which species perishes?~~

- measure system energy "in" and effectiveness

- ~~outran parameter prey: when number of prey in observation range of predator is smaller in next cycle [Olsen:
Evaluation statistics. We analyze all results in terms of the
number of each agent type (preyCount, predCount), how often prey
outrun predator (calculated as a decrease in neighboring predators
after movement, outran), how often predator catches prey (preda-
tor eats, caught), how long the simulation runs before prey and
predator decrease to zero (ending), how often prey eat (preyEat),
and each species’ hunger level (preyHunger, predHunger)].~~ 

- ~~Take measure of Prey outrunning Predators when they are in the "inner" or "outer" ring of Predator~~

~~Metrics:
n_active_agents : done
prey_outrun_predator
how often predator catches prey
how often prey eats grass
episode length
n_stupid moves prey~~

- ~~Make train.py train only. Remove eval.~~


#### Long Term:
1. Construct an easy out-of-the-box running example: python train.py and python evaluate.py, or a pre-trained program.
2. Create starter Notebook or Colab 
3. Badges in readme
4. Implement environment with SuperSuit's black death

