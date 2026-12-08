# Learning Resources

A curated resource map. Use one primary source per topic, then consult references to resolve gaps. Links are external; check the linked project's current installation instructions before pinning versions.

## A. Core textbook and conceptual foundations

| Resource | Best for | Suggested use |
|---|---|---|
| [Sutton & Barto — Reinforcement Learning: An Introduction (2nd ed.)](http://incompleteideas.net/book/the-book-2nd.html) | Canonical foundations: bandits, MDPs, dynamic programming, Monte Carlo, TD, eligibility traces, function approximation | Read selected chapters alongside Labs 1–3; keep as a reference |
| [OpenAI Spinning Up](https://spinningup.openai.com/en/latest/) | Intuition, policy-gradient derivations, algorithm taxonomy, research practice and key papers | Primary conceptual companion for the whole sprint |
| [David Silver's UCL RL course](https://www.davidsilver.uk/teaching/) | Clear lecture sequence for foundations and classical RL | Use when textbook explanations feel too compressed |
| [Berkeley CS285](https://rail.eecs.berkeley.edu/deeprlcourse/) | Deep RL, control, imitation, model-based methods and advanced concepts | Follow selected lectures after the foundations or for capstone context |
| [Lilian Weng — posts on RL](https://lilianweng.github.io/) | Accessible technical explanations and connections across methods | Read targeted posts when a topic needs another perspective |

## B. Hands-on courses

| Resource | Coverage | Suggested use |
|---|---|---|
| [Hugging Face Deep RL Course](https://huggingface.co/learn/deep-rl-course/unit0/introduction) | Interactive, implementation-focused course from fundamentals through deep RL | Units 0–4 align with setup, tabular RL, DQN and policy gradients; continue beyond the sprint as useful |
| [Dive into Deep Learning — RL chapter](https://d2l.ai/chapter_reinforcement-learning/index.html) | Textbook-style explanations and code-oriented treatment | Alternate explanation and exercises |
| [Berkeley CS285](https://rail.eecs.berkeley.edu/deeprlcourse/) | University-level deep RL course | Use as a deeper follow-on, not a prerequisite for each daily session |

## C. Environments and APIs

| Resource | Purpose |
|---|---|
| [Gymnasium documentation](https://gymnasium.farama.org/) | Environment API, classic control, toy text, Box2D and custom environments |
| [Gymnasium: create a custom environment](https://gymnasium.farama.org/introduction/create_custom_env/) | Capstone environment design and validation |
| [PyTorch tutorials](https://pytorch.org/tutorials/) | Tensor, autograd, neural network and optimization refreshers |
| [Weights & Biases RL guide](https://docs.wandb.ai/guides/integrations/stable-baselines-3/) | Optional experiment tracking; local CSV/JSON logging is sufficient at first |

## D. Reference implementations and benchmarks

Use these after your own attempt. They are comparison targets, not starter code to paste.

| Project | Why it matters |
|---|---|
| [CleanRL](https://github.com/vwxyzjn/cleanrl) | Readable single-file implementations, useful for line-by-line PPO/DQN comparisons |
| [Stable-Baselines3](https://stable-baselines3.readthedocs.io/en/master/) | Reliable library baselines and evaluation utilities |
| [RL Baselines3 Zoo](https://github.com/DLR-RM/rl-baselines3-zoo) | Training configurations, tuned baselines and experiment tooling |
| [PufferLib](https://github.com/PufferAI/PufferLib) | Higher-throughput environments and training infrastructure for later exploration |
| [Gymnasium](https://github.com/Farama-Foundation/Gymnasium) | Standard environment API and reference environment implementations |

## E. Papers and implementation readings

Read the paper after understanding the problem the method solves. For every paper, record: problem, key idea, objective/update, assumptions, experiments, limitations and one reproduction question.

| Topic | Paper / reading |
|---|---|
| DQN | [Human-level control through deep reinforcement learning (Mnih et al., 2015)](https://doi.org/10.1038/nature14236) |
| Policy gradients | [Spinning Up: policy-gradient derivation](https://spinningup.openai.com/en/latest/spinningup/rl_intro3.html) |
| PPO | [Proximal Policy Optimization Algorithms (Schulman et al., 2017)](https://arxiv.org/abs/1707.06347) |
| PPO implementation details | [The 37 Implementation Details of PPO](https://iclr-blog-track.github.io/2022/03/25/ppo-implementation-details/) |
| GAE | [High-Dimensional Continuous Control Using Generalized Advantage Estimation](https://arxiv.org/abs/1506.02438) |
| SAC | [Soft Actor-Critic: Off-Policy Maximum Entropy Deep RL](https://arxiv.org/abs/1801.01290) |
| TD3 | [Addressing Function Approximation Error in Actor-Critic Methods](https://arxiv.org/abs/1802.09477) |
| Model-based RL | [World Models](https://arxiv.org/abs/1803.10122) |
| Offline RL | [A Survey of Offline RL: Taxonomy, Review, and Open Problems](https://arxiv.org/abs/2005.01643) |
| RLHF background | [Deep Reinforcement Learning from Human Preferences](https://arxiv.org/abs/1706.03741) |
| GRPO / LLM reasoning | [DeepSeekMath](https://arxiv.org/abs/2402.03300) |

## F. Optional visual / lecture resources

- [David Silver's RL lectures](https://www.youtube.com/playlist?list=PLqYmG7hTraZBKeNJ-JE_eyJHZ7XgBoAyb)
- [Berkeley CS285 lecture recordings](https://rail.eecs.berkeley.edu/deeprlcourse/)
- [Andrej Karpathy — Pong from Pixels](https://karpathy.github.io/2016/05/31/rl/)

## Recommended reading order

1. Spinning Up Key Concepts + Sutton & Barto Ch. 1–3.
2. Sutton & Barto Ch. 2 and 6 while implementing bandits / TD control.
3. Hugging Face Units 2–4 while building tabular RL, DQN and policy gradients.
4. DQN paper while debugging your DQN.
5. PPO paper + GAE paper + implementation-details article before implementing PPO.
6. CleanRL and SB3 only after your own working attempt.
7. Choose advanced readings based on the capstone question.

## Resource hygiene

- Prefer the official docs and original papers for APIs and claims.
- Links can move and packages can change; verify current versions at setup time.
- An external course is optional support, not a substitute for implementing the algorithm.
- Do not attempt to read every resource in this file during the 21-day sprint.
