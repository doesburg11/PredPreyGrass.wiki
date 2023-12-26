Not able to use the standard PettingZoo procedure to remove agents from 'self.agents' array.
Knights-Archer-Zombies environment documentation states:
"This environment allows agents to spawn and die, so it requires using SuperSuit’s Black Death wrapper,
 which provides blank observations to dead agents rather than removing them from the environment."

 Possible workaround. Maintain the self.agents array from creation onwards
 At death:

 -remove the agent from the agent layer, so other agents cannot observe the
 dead agents.

 -Change all relevant values to zero