Environment: predator_prey_gras_fixed_rewards.py

***Predators***: In the trained configuration, predators tend to hover around grass agents to capture prey. However, this strategy is less frequent when 'energy_loss_per_step_predator' becomes more negative, incentivizing predators to abandon the 'wait-and-see' approach.

***Prey*** Since the prey and predators strictly move within a Von Neumann neighborhood (left/right/up/down/stay) rather than a Moore neighborhood, it is might be tempting to assume that prey can consistently outmaneuver a given predator, ensuring it is never caught. However this is under the conditions that: 
1) the agents move in a turn-based fashion and 
2) no other predators are involved in catching that specific prey. 

This escape possibility is because a prey, even when at risk of being caught in the immediate next turn by a predator, can always make a single step towards a position where the threatening predator needs to move at least two times to catch it.

However, this prey behavior goes unnoticed in the above display because the simulation is trained in a parallel environment where all agents decide simultaneously, rather than in a turn-based fashion. To recap: the simulation is parallel trained but evaluated in a turn based fashion (as displayed above). 

***Prey*** At first glance, Prey are sometimes relatively easy caught by Predators. This is maybe due to that no incentive is given for "not dying". Maybe a (severe) penalty for being eaten can result in more sophisticated escape techniques from Prey. 
