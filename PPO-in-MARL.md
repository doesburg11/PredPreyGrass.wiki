In the context of Proximal Policy Optimization (PPO), batch processing refers to the way PPO collects and processes data for training the policy and value networks.

batch size = n_steps × n_envs × n_agents


n_steps:

In the context of Stable-Baselines3's PPO, n_steps refers to the number of timesteps collected by each environment during a single rollout before performing a policy update. It is a key hyperparameter that determines how much data PPO collects from the environment in each batch.

Difference between Total Rollout Size and Batch Size

| Feature                 | Total Rollout Size                          | Batch Size                                      |
|-------------------------|---------------------------------------------|------------------------------------------------|
| **Definition**          | Total timesteps collected in a single rollout. | Amount of data used for each gradient update.  |
| **Computation**         | `n_steps * n_envs * n_agents`               | User-defined hyperparameter.                  |
| **Scope**               | Covers all the data gathered during a rollout. | A subset of the rollout used in one update.   |
| **Role in PPO**         | Defines the total data collected before optimization. | Defines the data processed in each gradient step. |
| **Hyperparameter?**     | Determined by `n_steps`, `n_envs`, and (if applicable) `n_agents`. | Set by the user, independent of rollout size. |


Default batch_size in Stable-Baselines3 PPO is equal to the total rollout size (n_steps * n_envs).
While this is suitable for many scenarios, explicitly specifying batch_size can provide finer control over mini-batch updates and computational efficiency, especially for larger rollouts.
