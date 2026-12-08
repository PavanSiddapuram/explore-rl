# Explore RL

A build-first, research-minded path through reinforcement learning. This repository is a curriculum, experiment log, and implementation workspace—not a collection of copied notebooks.

**Default pace:** 21-day sprint, ~2 focused hours/day. Extend it whenever a concept or experiment needs more time. Keep other commitments (including the daily DSA floor) separate.

## Learning contract

For every algorithm:

1. Read the smallest useful slice of theory.
2. Derive the update/objective in your own notes.
3. Implement it independently before opening a reference implementation.
4. Test correctness on a small environment.
5. Run controlled experiments with fixed seeds and logged configurations.
6. Compare against a trusted implementation and explain the differences.
7. Write what failed, what changed, and what the evidence supports.

Do not optimize for checking boxes. Optimize for being able to explain, implement, debug, and evaluate an agent.

## Roadmap

| Stage | Focus | Main build | Exit evidence |
|---|---|---|---|
| 0 | Setup and agent-environment loop | Random CartPole agent | Correct Gymnasium loop, episode returns |
| 1 | Bandits, MDPs, tabular control | Bandits, Q-learning, SARSA | Curves and policy comparison |
| 2 | Deep value-based RL | DQN from scratch | Ablations + SB3 comparison |
| 3 | Policy gradients | REINFORCE, baselines, Actor-Critic | Multi-seed variance comparison |
| 4 | Policy optimization | PPO from scratch | CleanRL comparison + clip study |
| 5 | Open-ended project | Custom environment + trained policy | Baseline, reproducible experiments, demo |
| Extension | Beyond the sprint | SAC/TD3, model-based, offline, multi-agent, RL for LLMs | A focused follow-on project |

The detailed schedule lives in [ROADMAP.md](ROADMAP.md). Resource links and when to use them are in [RESOURCES.md](RESOURCES.md). Lab contracts are in [labs/](labs/).

## Repository map

```text
.
├── README.md
├── ROADMAP.md
├── RESOURCES.md
├── SETUP.md
├── EXPERIMENT_PROTOCOL.md
├── progress/
│   └── WEEKLY_CHECKLIST.md
├── labs/
│   ├── 00-agent-loop.md
│   ├── 01-tabular-rl.md
│   ├── 02-dqn.md
│   ├── 03-policy-gradients.md
│   ├── 04-ppo.md
│   └── 05-capstone.md
├── templates/
│   ├── LAB_README_TEMPLATE.md
│   └── EXPERIMENT_LOG_TEMPLATE.md
└── src/
    └── .gitkeep
```

## Core principles

- **No reference-first coding.** References are for review after an honest attempt.
- **Baselines matter.** Compare against random, simple heuristic, and/or established library baselines.
- **Separate training and evaluation.** Never report training return as the only evidence of performance.
- **Multiple seeds.** Use at least 3 for exploratory comparisons and preferably 5+ for claims.
- **Log the full setup.** Environment version, hyperparameters, seeds, evaluation protocol and code revision.
- **Treat failure as data.** RL is noisy; one lucky curve is not evidence of a robust result.
- **No arbitrary domain lock-in.** Capstone choice is based on learning value, testability, measurable outcomes, and available compute—not on previous work experience.

## Start here

1. Read [SETUP.md](SETUP.md) and create your environment.
2. Open [ROADMAP.md](ROADMAP.md) and follow Day 1.
3. Use the relevant lab contract in [labs/](labs/).
4. Copy the templates in [templates/](templates/) into each implementation folder as you begin.

## Expected deliverables

Every lab should end with:
- a runnable implementation and a short run command;
- a plot of learning/evaluation behavior (where meaningful);
- configuration and seed records;
- a reference comparison;
- a concise failure analysis: **what broke, how you diagnosed it, and what changed**.

## Scope and caveats

This sprint builds foundations and practical implementation skill. It does not make someone an RL researcher in three weeks. Advanced topics—continuous control, model-based RL, offline RL, multi-agent RL, exploration, safety, and RL for language models—need dedicated follow-on study.

See [RESOURCES.md](RESOURCES.md) for textbooks, courses, papers, environment APIs, and reference implementations.
