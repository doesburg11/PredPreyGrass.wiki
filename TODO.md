#### Short Term:
Environment:
predpreygrass_create_agents

0. ~~If energy prey > treshold:
create prey offspring at a random spot which is not occupied by prey~~ STATUS: PASSED

1. ~~Since reusing "dead" agents is probably flawed according to chatGPT, implement a version without reusing? Perhaps evaluate the two versions. Not reusing agents could be very computationally intensive.~~ STATUS: PASSED; ~~seems ok by me; tuple sampling by a new agent (S,A,R,S') are not depending on past (cumulative) rewards.~~

2. ~~Graphically get rid of the agents with energy = 0? To scale up visualization.~~ STATUS: ON HOLD, still limited

3. ~~position prey offspring in the nearest non-prey cell to the parent?~~ STATUS: ON HOLD, no immediate use

4. ~~If energy predator > treshold:
create predator offspring at a random spot which is not occupied by another predator.~~ STATUS: PASSED

5. ~~Introduce penalty for dying prey? The baseline simulation finds that Prey are not very clever in escaping Predators.
Maybe they need more incentive.~~ STATUS: PASSED

6. Implement age and death by age, higher probability when agents get older. 

7. ~~store n_active_agents in time cycle array for display of Lotka-Volterra~~. STATUS: PASSED

8. ~~Alternative rendering other than human? For faster results, once per cycle?~~ STATUS: ON HOLD

9. ~~Grass agents regrow at another (random) spot~~ STATUS: PASSED

10. Grass agents are clustered instead of randomly distributed? Other grass reproduction mechanism?

11. ~~Render function in module~~? STATUS: ON HOLD

13. Own energy in observation? max_speed depending on energy?  speed (number of gird cells in one step? ) a choice? Heavier penalty on moving, incentivices not moving, giving others a chance to move faster (at a cost). Limit max_energy? Only eat when necessary, save energy otherwise? Avoidance behavior if fully energized? Limited age?

14. ~~No eating reward, only survival and reproduction rewards? Sparse rewards?~~ STATUS: PASSED

15. Implement metric: len_per_episode for tracking success of ecosystem. Probably in Tensorboard? (Despite that EvalCallBack does not work with non-gymnasium env)

-- Optionality to display energy graph with "human" grid, in evaluate file

-- age?

-- length episode in evaluate files max_len/min_len? also detect which species perishes?

-- measure system energy "in" and effectiveness


-- outran parameter prey: when number of prey in observation range of predator is smaller in next cycle [Olsen:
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







#### Long Term:
1. Construct an easy out-of-the-box running example: python train.py and python evaluate.py, or a pre-trained program.
2. Create starter Notebook or Colab 
3. Badges in readme

