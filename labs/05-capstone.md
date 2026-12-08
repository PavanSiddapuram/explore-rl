# Lab 5 — Open-Ended RL Capstone

**Timebox:** 4–5 days in the sprint; extend if the problem requires it.

## Selection rule

Choose based on the quality of the sequential decision problem, not your existing background. A good capstone has:
- clear observations and actions;
- a defensible reward or objective;
- a working simulator or reproducible environment;
- measurable constraints and success conditions;
- a credible non-RL baseline;
- diagnostic visibility and manageable compute requirements.

Possible domains:
- autonomous navigation and control;
- scheduling or resource allocation;
- inventory, energy or queue management;
- strategic games and multi-agent coordination;
- scientific experiment selection;
- adaptive systems;
- geometry or manufacturing optimization;
- another problem justified by a short proposal.

## Day 17 — Formulate

Write a problem statement and define:
- state/observation;
- action space;
- transition dynamics;
- reward components;
- episode start/end conditions;
- constraints and safety considerations;
- evaluation metrics;
- random and heuristic baselines.

Do not assume the reward is correct just because it produces learning. Identify possible reward hacking.

## Day 18 — Build and validate environment

Follow the [Gymnasium custom environment guide](https://gymnasium.farama.org/introduction/create_custom_env/).

Implement reset, step, observation/action spaces and render when useful. Add tests for:
- observation shape and dtype;
- action validity;
- deterministic reset under a fixed seed;
- reward calculation;
- terminal/truncation behavior;
- no invalid state transitions.

Run random and heuristic policies before training.

## Day 19 — Train

Use SB3 PPO as a baseline. Keep a fixed config and evaluation protocol. Compare with random and heuristic policies. Save checkpoints and metrics.

## Day 20 — Experiments

Choose a small controlled study: reward shaping, hyperparameters, dynamics variation, generalization, or seed sensitivity. Change one factor at a time. Record both successes and failures.

## Day 21 — Deliver

- reproducible setup/run instructions;
- environment specification and architecture diagram;
- 2-minute demo;
- training and evaluation curves;
- baseline comparison;
- seed/config table;
- failure modes, limitations and next experiments.

## Capstone acceptance criteria

Someone else can run the environment, execute a small training/evaluation job, and understand what was demonstrated. The README distinguishes observed evidence from speculation. The agent must be compared with a sensible baseline; beating a random agent alone is not enough.
