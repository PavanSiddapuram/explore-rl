# Lab 4 — Proximal Policy Optimization from Scratch

**Timebox:** 4–5 days. This is the main implementation lab.

## Read

- [PPO paper](https://arxiv.org/abs/1707.06347)
- [Spinning Up PPO](https://spinningup.openai.com/en/latest/algorithms/ppo.html)
- [Generalized Advantage Estimation](https://arxiv.org/abs/1506.02438)
- [The 37 Implementation Details of PPO](https://iclr-blog-track.github.io/2022/03/25/ppo-implementation-details/)
- [CleanRL PPO](https://docs.cleanrl.dev/rl-algorithms/ppo/)

## Implement in stages

1. Actor and critic networks (start with a discrete action distribution).
2. Rollout buffer storing observations, actions, rewards, values, old log-probabilities, termination/truncation masks.
3. TD residuals and GAE.
4. Returns and normalized advantages.
5. Probability ratio and clipped policy objective.
6. Value-function loss and optional value clipping.
7. Entropy bonus.
8. Minibatch sampling and multiple optimization epochs.
9. Gradient clipping, metrics and evaluation.

Policy ratio:

`r_t(theta) = exp(log_pi_theta(a_t|s_t) - log_pi_old(a_t|s_t))`

Clipped objective:

`min(r_t * A_t, clip(r_t, 1-epsilon, 1+epsilon) * A_t)`

## Validation

- Unit-test GAE with a hand-computed short trajectory.
- Check finite losses and gradients.
- Check log-probability consistency before and after updates.
- Train on CartPole before attempting continuous control.
- Compare against CleanRL after your own implementation.
- Compare clip ranges 0.05, 0.2 and 0.5 while holding other settings fixed.

## Completion gate

Explain every major implementation decision and its expected consequence. Include the code-diff notes, evaluation curves and seed variability. Do not call a single successful run proof of correctness.
