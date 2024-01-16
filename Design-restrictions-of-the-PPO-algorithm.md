### Restrictions for design of the environment 
1. All Observation ranges must be equal
2. All Observation spaces must be equal
3. All action spaces must be equal
4. The number of agents must remain equal

 
#### workarounds:
ad 1. Implement an overall max_observation_range and a specific (smaller) observation range per agent by zero-ing all non-observable cells. Do mind that setting the max_observation_range unneededly high will result in unneeded computing time loss.
 
ad 2. Implement an overall maximum observation space. In this case a specific observation channel can have a value high at max(n_predators,n_prey,n_max)
 
mad 3. Implement an overall (maximal) action_range and (heavily) penalize actions which are usually prohibited. Do Mind that setting the action_range unneededly high will result in unneeded computing time loss.