### Restrictions for design of the environment 
1. All Observation ranges must be equal
2. All Observation spaces must be equal
3. All action spaces must be equal

 
#### workarounds:
ad 1. Implement an overall maximum observation range and a specific (smaller) observation range per agent by zero-ing all non-observable cells.
 
ad 2. Implement an overall maximum observation space. In this case a specific observation channel can have at the mo
 
ad 3. Implement an overall n_possible_actions and heavily penalize actions which are usually prohibited 