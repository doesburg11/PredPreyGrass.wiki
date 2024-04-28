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

9. Grass agents regrow at another (random) spot

10. Grass agents are clustered instead of randomly distributed

11. Render function in module?


Environment:
predpreygrass_energy_rewards

Separate energy and rewards, they probably should not be the same: energy is the physical state of the agent, whereas rewards 
are the incentives for the agent to act in a certain way. Maybe it is something like: the "map is not the territory". Rewards is the "map" and energy is the "territory" (real world) 

#### Long Term:
1. Construct an easy out-of-the-box running example: python train.py and python evaluate.py, or a pre-trained program.
2. Create starter Notebook or Colab 
3. Badges in readme

