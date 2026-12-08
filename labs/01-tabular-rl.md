# Lab 1 — Bandits and Tabular Reinforcement Learning

**Timebox:** 2–3 days. **Rule:** use NumPy for the learning algorithms; Gymnasium may supply environments.

## Read

- [Sutton & Barto, Chapter 2](http://incompleteideas.net/book/the-book-2nd.html) — multi-armed bandits.
- Sutton & Barto, Chapters 3 and 6 — MDPs and temporal-difference control.
- [Hugging Face Deep RL Course, Unit 2](https://huggingface.co/learn/deep-rl-course/unit2/introduction).

## Build A — 10-armed bandit

- Implement a stationary 10-armed testbed.
- Implement epsilon-greedy action selection and incremental sample-average value updates.
- Compare epsilon = 0, 0.01, 0.1 over repeated independent runs.
- Plot average reward and percentage of optimal actions.

## Build B — Q-learning and SARSA

Implement on FrozenLake and Taxi (then CliffWalking):
- Q table;
- epsilon-greedy policy;
- epsilon schedule;
- configurable learning rate `alpha`, discount `gamma`, episodes and seed;
- correct terminal handling;
- greedy-policy evaluation with exploration disabled.

Q-learning target:

`r + gamma * max_a_prime Q(s_prime, a_prime)`

SARSA target:

`r + gamma * Q(s_prime, a_prime)`

Use the actual sampled next action for SARSA. Do not evaluate the next-state value after a terminal transition.

## Experiments

- Q-learning vs SARSA on CliffWalking.
- Explore how epsilon and learning rate affect results.
- Record the environment's slippery setting on FrozenLake.
- Use multiple seeds and evaluate the final greedy policy.

## Completion gate

Explain on-policy vs off-policy learning, derive both updates, and describe why CliffWalking may produce different routes under ongoing exploration. Include curves, policy visualization and failure notes.
