#### Short Term:
Environment:
predpreygrass_create_agents

1. Since reusing "dead" agents is probably flawed, implement a version without reusing? Perhaps evaluate the two versions. Not reusing agents could be very computationally intensive. tuple sampling by a new agent (S,A,R,S') are not depending on past (cumulative) rewards? Find out how sampling works in sb3. Implement callback logger.

2. Implement age and death by age, higher probability when agents get older. 

3. Grass agents are clustered instead of randomly distributed? Other grass reproduction mechanism?

4. Own energy in observation? max_speed depending on energy?  speed (number of gird cells in one step? ) a choice? Heavier penalty on moving, incentivices not moving, giving others a chance to move faster (at a cost). Limit max_energy? Only eat when necessary, save energy otherwise? Avoidance behavior if fully energized? Limited age?

5. ~~Implement metric: len_per_episode for tracking success of ecosystem. Probably in Tensorboard? (Despite that EvalCallBack does not work with non-gymnasium env) length episode in evaluate files max_len/min_len? also detect which species perishes?~~

6. measure system energy "in" and effectiveness

7. outran parameter prey: when number of prey in observation range of predator is smaller in next cycle [Olsen:
Evaluation statistics. We analyze all results in terms of the
number of each agent type (preyCount, predCount), how often prey
outrun predator (calculated as a decrease in neighboring predators
after movement, outran), how often predator catches prey (preda-
tor eats, caught), how long the simulation runs before prey and
predator decrease to zero (ending), how often prey eat (preyEat),
and each species’ hunger level (preyHunger, predHunger)]

Metrics:
n_active_agents : done
prey_outrun_predator
how often predator catches prey
how often prey eats grass
episode length
n_stupid moves prey

8. ~~Make train.py train only. Remove eval.~~







#### Long Term:
1. Construct an easy out-of-the-box running example: python train.py and python evaluate.py, or a pre-trained program.
2. Create starter Notebook or Colab 
3. Badges in readme

