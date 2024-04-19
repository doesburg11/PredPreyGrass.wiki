Environments:
predpreygrass_create_agents and predpreygras_regrowth_grass:

problem: remove predefined inactive learning agents from grid to prevent "standing-in-the-way" to active peers. remember that peers (whether or not active) cannot occupy the same cell.

possible solution: "park" inactive cells at reset to position a position outside the active gridworld (for example[-1,-1]) and make the original cell occupy-able again.

Environment:
predpreygrass_energy_rewards

You have to separate energy and rewards: energy is the physical state of the agent, whereas rewards 
are the incentives for the agent to act in a certain way.
