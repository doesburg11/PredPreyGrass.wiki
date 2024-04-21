#### Short Term:
Environment:
predpreygrass_create_agents

Since reusing "dead" agents is probably flawed according to chatGPT, implement a version without reusing. Perhaps evaluate the two versions. Not reusing agents could be very computationally intensive. Graphically get rid of the agents with energy = 0?



~~If energy prey > treshold:
create prey offspring at a random spot which is not occupied by prey~~ PASSED

position prey offspring in the nearest non-prey cell to the parent? IN PROGRESS


If energy predator > treshold:
create predator offspring at a random spot which is not occupied by another predator

Introduce penalty for dying prey?

Environment:
predpreygrass_energy_rewards

Separate energy and rewards: energy is the physical state of the agent, whereas rewards 
are the incentives for the agent to act in a certain way.
#### Long Term:
1. Construct an easy out-of-the-box running example: python train.py and python evaluate.py
2. Create starter Notebook or Colab 
3. Badges in readme

