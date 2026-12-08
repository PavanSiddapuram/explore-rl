# Lab 3 — Policy Gradients and Actor-Critic

**Timebox:** 2–3 days. **Framework:** PyTorch. **Environment:** CartPole.

## Read

- [Spinning Up: Deriving the Simplest Policy Gradient](https://spinningup.openai.com/en/latest/spinningup/rl_intro3.html)
- [Karpathy: Pong from Pixels](https://karpathy.github.io/2016/05/31/rl/)
- [Hugging Face Deep RL Course, Unit 4](https://huggingface.co/learn/deep-rl-course/unit4/introduction)

## Build A — REINFORCE

- Stochastic categorical policy for discrete CartPole actions.
- Collect complete trajectories.
- Store log probabilities and rewards.
- Compute discounted returns.
- Optimize the score-function policy-gradient objective.

## Build B — reduce variance

- Add reward-to-go.
- Add a state-independent baseline, then a learned value baseline.
- Compare return/gradient variability across multiple seeds.

## Build C — Actor-Critic

Implement actor and critic losses. Be explicit about whether the networks share a backbone. Explain what the critic bootstraps and what the actor optimizes.

## Completion gate

Provide the derivation, curves, five-seed summary where compute allows, and an explanation of why a baseline can reduce variance without changing the expected policy gradient (under the standard action-independence condition).
