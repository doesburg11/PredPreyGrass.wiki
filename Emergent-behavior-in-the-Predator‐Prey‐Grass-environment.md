Environment: predator_prey_grass.py

***Predators***: 

- In the trained configurations, Predators tend to hover around grass agents to capture prey. However, this strategy is less frequent when 'energy_gain_per_step_predator' becomes more negative, incentivizing Predators to abandon the 'wait-and-see' approach. 

- Predators pursue prey even when there is no reward for eating Prey in the reward function. In such cases, they consume Prey as a means to reproduce, a process that requires sufficient energy. The threshold energy level for reproduction can only be attained through consuming prey. Therefore, Predators learn to consume prey without the promise of immediate rewards, but   attain a reward for reproduction.

- Predators sometimes engage into cooperation with another Predator to catch a single Prey. However, the benchmark configuration only gives a reward to the one Predator who ultimately catches the Prey. Therefore, this cooperating behavior can only be attributed to the higher overall probability per agent to catch a Prey in tandem.

***Prey***:

- Prey try to escape attacking Predators. Moreover, Prey apparently find out the observation range of Predators and sometimes try to stay out outside the Predator's observation range. This is obviously only the case if Prey have a larger observation range than Predators.

- Since the prey and predators strictly move within a Von Neumann neighborhood (left/right/up/down/stay) rather than a Moore neighborhood, it might be tempting to assume that prey can consistently outmaneuver a given predator, ensuring it is never caught. However this is under the conditions that: 
1) the agents move in a turn-based fashion
2) no other predators are involved in catching that specific prey; ie. no cooperation among Predators. 

This escape possibility is because a prey, even when at risk of being caught in the immediate next turn by a predator, can always make a single step towards a position where the threatening predator needs to move at least two times to catch it.

However, this particular Prey behavior goes largely unnoticed in benchmark display because the simulation is trained in a *parallel* environment where all agents decide simultaneously, rather than in a turn-based fashion (remember: the simulation is parallel trained but evaluated in a turn based fashion). 

At first glance, Prey let themselves sometimes easily caught by Predators in the benchmark configuration. This is maybe due to that no penalty is given for "dying". When a (severe) penalty for being eaten by Predators is given, then Prey tend to be more careful and stay out of the observation range of Predators more often.

This is illustrated by tuning the death_reward_prey in the configuration:  

<p align="center"><i>Evading behavior Prey towards Predators can be enforced by penalizing death for Prey</i></p>
<p align="center">
    <img src="https://github.com/doesburg11/PredPreyGrass/blob/main/assets/images/death_reward_prey_v_episode_length.png" width="450" height="270"/>
</p>

Prey are still trying to escape from Predators, even when the penalty for dying is set to zero. This is because the "ultimate" reward is for reproduction for Prey, which is optimized when Prey are evading Predators. However, if an additional penalty for dying is introduced, Prey will try to avoid Predators even more. This can be concluded from a rising average age of Prey when the penalty is increased to -5 (thereafter the system breaks).

