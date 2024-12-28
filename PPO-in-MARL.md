In the context of Proximal Policy Optimization (PPO), batch processing refers to the way PPO collects and processes data for training the policy and value networks.

batch size = n_steps × n_envs × n_agents


n_steps:

In the context of Stable-Baselines3's PPO, n_steps refers to the number of timesteps collected by each environment during a single rollout before performing a policy update. It is a key hyperparameter that determines how much data PPO collects from the environment in each batch.


