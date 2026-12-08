# Lab 2 — Deep Q-Networks from Scratch

**Timebox:** 3–4 days. **Framework:** PyTorch. **Start:** CartPole; then try LunarLander if the environment dependency works.

## Read

- [Hugging Face Deep RL Course, Unit 3](https://huggingface.co/learn/deep-rl-course/unit3/introduction)
- [Mnih et al. (2015), DQN](https://doi.org/10.1038/nature14236)
- [CleanRL](https://github.com/vwxyzjn/cleanrl) — inspect only after your implementation attempt.

## Implement

1. Replay buffer with transition storage and random batch sampling.
2. MLP Q-network.
3. Online and target networks.
4. Epsilon-greedy action selection and schedule.
5. TD target with correct terminal masking.
6. Optimizer update, gradient handling and target-network synchronization.
7. Checkpointing, logging and separate deterministic/greedy evaluation.

For discrete actions:

`target = reward + gamma * (1 - terminated) * max_a Q_target(next_state, a)`

This simplified expression is not a substitute for carefully deciding how time-limit truncation should bootstrap in the chosen environment and wrapper setup.

## Experiments

- Baseline DQN on CartPole.
- Remove target network.
- Remove replay buffer.
- Change target update frequency.
- Compare with SB3 DQN under an equivalent evaluation protocol.
- Try LunarLander-v3 if Box2D support is available.

## Diagnose before tuning

Check transition shapes, action indexing, target detach/no-grad, replay warm-up, done masks, reward scale, target synchronization, exploration decay and evaluation exploration.

## Completion gate

Explain why replay and target networks were introduced; report ablation results across seeds; document differences from a reference implementation.
