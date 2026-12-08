# 21-Day Reinforcement Learning Roadmap

**Pace:** ~2 hours/day. **Format:** five implementation labs plus a capstone, with setup and benchmark days. The schedule is a default cadence, not a deadline. Extend difficult days instead of rushing.

## How to use the calendar

For each session, reserve roughly:
- 10–15 min: recall yesterday's ideas and write a question;
- 20–30 min: focused reading / derivation;
- 55–65 min: implement independently;
- 10–15 min: run a test or controlled experiment;
- 5–10 min: record observations and next steps.

The implementation time is protected. Do not turn the course into passive video consumption.

## Phase 0 — Foundations and setup

### Day 1 — Setup and the agent loop
**Read:** Spinning Up, Key Concepts; Gymnasium CartPole docs.  
**Build:** a random-action agent on `CartPole-v1`; log episode return and length; render one episode.  
**Understand:** observation/state, action, reward, policy, return, trajectory, episode, termination vs truncation.  
**Evidence:** a working script and return plot.  
**Checkpoint:** explain one call to `reset()` and one call to `step()` without notes.

## Lab 1 — Tabular RL from scratch (Days 2–4)

### Day 2 — Multi-armed bandits
**Read:** Sutton & Barto, Chapter 2; HF Deep RL Course Unit 2.  
**Build:** a 10-armed bandit simulator; epsilon-greedy action selection; incremental action-value estimates. Compare epsilon values 0, 0.01 and 0.1 (same environment seeds where possible).  
**Understand:** exploration/exploitation, optimistic initialization, sample averages vs constant step sizes.  
**Evidence:** average reward and optimal-action percentage curves.

### Day 3 — MDPs and Q-learning
**Read:** Sutton & Barto, Chapters 3 and 6.5.  
**Build:** tabular Q-learning on FrozenLake and Taxi. Expose alpha, gamma, epsilon schedule, episode count and seed as arguments.  
**Understand:** state/action/reward/transition, return, Bellman optimality, bootstrapping, terminal transitions.  
**Evidence:** evaluation success rate and a visualized greedy policy. Note FrozenLake's slippery/non-slippery setting.

### Day 4 — SARSA and control comparison
**Read:** Sutton & Barto, Sections 6.4–6.5.  
**Build:** SARSA; compare against Q-learning on CliffWalking.  
**Understand:** on-policy vs off-policy learning and why exploratory behavior can change the learned route.  
**Evidence:** matched hyperparameters where meaningful, learning curves over multiple seeds, and a short interpretation.

**Lab 1 exit gate:** implement both updates from memory; explain every term and identify how terminal next-state handling changes the target.

## Lab 2 — Deep Q-Networks (Days 5–8)

### Day 5 — DQN components
**Read:** Mnih et al. (2015); Hugging Face Unit 3.  
**Build:** replay buffer, PyTorch Q-network, target network, epsilon-greedy action selection, transition batching.  
**Understand:** function approximation, TD target, replay, target-network stabilization, gradient clipping.  
**Evidence:** unit tests for buffer sampling, tensor shapes and target calculation.

### Day 6 — DQN on CartPole
**Build:** complete DQN training and evaluation loop. Keep hyperparameters configurable. Save model checkpoints and episode/evaluation metrics.  
**Understand:** update frequency, warm-up steps, target sync cadence, terminal masking, optimizer behavior.  
**Evidence:** independent evaluation curve; save a reproducible config.

### Day 7 — DQN ablations
**Run:** baseline DQN; no target network; no replay buffer. Change one factor at a time.  
**Understand:** correlated samples, moving targets and instability. Outcomes are empirical, not guaranteed.  
**Evidence:** curves and an explanation of what the ablation did in your runs.

### Day 8 — Benchmark and harder environment
**Build/run:** Stable-Baselines3 DQN on the same discrete-action environment; attempt LunarLander-v3 if installed and supported.  
**Compare:** reward, sample efficiency, variability, wall-clock time, implementation choices.  
**Evidence:** comparison table with matched evaluation protocol. Do not compare a training curve from one method to an evaluation curve from another.

**Lab 2 exit gate:** explain the DQN target, replay buffer, target network and what happens when each is removed.

## Lab 3 — Policy gradients and Actor-Critic (Days 9–11)

### Day 9 — REINFORCE
**Read:** Spinning Up policy-gradient derivation; Karpathy's Pong from Pixels; HF Unit 4.  
**Build:** stochastic policy network; collect complete episodes; compute returns; optimize log-probability-weighted returns. Start with CartPole.  
**Understand:** score-function estimator, likelihood-ratio trick, trajectory distribution.  
**Evidence:** training/evaluation curves and a derivation in your own words.

### Day 10 — Reward-to-go and baselines
**Build:** reward-to-go; add a baseline (start with a simple moving/constant baseline, then a state-value estimate if time permits).  
**Understand:** why a baseline independent of the action does not change the expected policy gradient but can reduce variance.  
**Evidence:** compare gradient/return variability over repeated seeds.

### Day 11 — Actor-Critic
**Build:** actor and learned critic; advantage estimate; critic regression loss.  
**Understand:** bias/variance trade-off, bootstrapping vs Monte Carlo returns, shared vs separate representations.  
**Evidence:** five-seed summary where feasible; mean and dispersion, not a single best run.

**Lab 3 exit gate:** explain the policy-gradient loss, the role of the critic, and how advantage differs from raw return.

## Lab 4 — Proximal Policy Optimization (Days 12–16)

### Day 12 — PPO mathematics
**Read:** PPO paper; Spinning Up PPO; 37 Implementation Details of PPO.  
**Derive:** probability ratio, clipped surrogate objective, value loss, entropy bonus, GAE.  
**Evidence:** annotated equations and a small numerical example of clipping.

### Day 13 — Rollout buffer and GAE
**Build:** rollout collection, observations/actions/log-probabilities/rewards/values, done masks, advantages and returns.  
**Test:** compare your GAE output against a hand-computed tiny trajectory.  
**Understand:** time-limit truncation vs true terminal state and bootstrap behavior.

### Day 14 — PPO update
**Build:** actor/critic, minibatch sampling, multiple epochs, ratio clipping, advantage normalization, value loss, entropy term, gradient clipping.  
**Test:** tensor shapes, finite losses, finite gradients, log-probability consistency.

### Day 15 — PPO on CartPole
**Run:** train your implementation; evaluate periodically using separate episodes. Diagnose failures systematically.  
**Inspect:** reward scale, action distribution, log-probability, KL movement, entropy, value loss, explained variance, episode boundaries.

### Day 16 — Reference comparison and clip experiment
**Compare:** your code to CleanRL's corresponding PPO implementation. Write down meaningful differences rather than cosmetic ones.  
**Experiment:** clip range 0.05, 0.2 and 0.5, holding other settings fixed.  
**Evidence:** plots and a comparison report. Use at least 3 seeds for exploratory results, 5+ if making stronger claims.

**Lab 4 exit gate:** explain each major PPO component and trace a collected transition through advantage calculation and an optimizer update.

## Lab 5 — Capstone (Days 17–21)

Choose the problem after finishing PPO. Do not assume it must relate to any previous domain or work experience.

### Day 17 — Select and formulate
Choose a problem with:
- a meaningful sequential decision;
- a simulator/environment that can be built or accessed;
- measurable rewards and constraints;
- a non-RL baseline;
- enough observability to diagnose failures;
- a scope that fits the available compute and time.

Write the problem statement, MDP/POMDP definition, evaluation protocol and risks. Candidate families: resource allocation, navigation/control, scheduling, games, energy management, scientific experimentation, adaptive systems, or geometry. Domain is open.

### Day 18 — Build the environment
Use Gymnasium's custom environment guide. Implement `reset`, `step`, observation/action spaces and termination rules. Add deterministic smoke tests and a random policy. Validate reward components and episode boundaries before training.

### Day 19 — Train and baseline
Train SB3 PPO as a known-good baseline. Also implement a random and/or simple heuristic baseline. Keep training and evaluation separate. Save configs, seeds and checkpoints.

### Day 20 — Experimental analysis
Run controlled reward/hyperparameter/seed or environment-variation experiments. Test generalization beyond training seeds/conditions. Report failures and uncertainty. Avoid changing many factors at once.

### Day 21 — Communicate
Deliver:
- short demo (about 2 minutes);
- environment and agent architecture diagram;
- training and evaluation curves;
- baseline comparison;
- experiment configuration and seed list;
- failure modes and limitations;
- reproducible instructions.

**Capstone exit gate:** another person can install the dependencies, run a small experiment, and understand what the result does—and does not—show.

## After the 21 days: choose a specialization

Do not try to cover every frontier topic at once. Pick one based on curiosity and prerequisite readiness.

| Track | Topics | Suggested first project |
|---|---|---|
| Continuous control | DDPG, TD3, SAC, action distributions | Pendulum / MuJoCo task |
| Model-based RL | learned dynamics, Dyna, MPC, planning, world models | compare model-free policy with learned-model planning |
| Offline RL | dataset support, extrapolation error, conservative learning | train from a fixed dataset; no online interaction |
| Exploration | intrinsic motivation, uncertainty, count-based methods | sparse-reward environment |
| Multi-agent RL | self-play, cooperation, centralized training | small competitive/cooperative game |
| Robotics and control | sim-to-real gap, constraints, domain randomization | simulated control task |
| RL for language models | reward models, preference optimization, GRPO, verifiable rewards | small arithmetic/verifiable-reward experiment |
| Safety and evaluation | reward hacking, constraints, robustness, reproducibility | red-team an agent's reward specification |

The three-week sprint is a foundation. Mastery requires continued projects, reading, and replications.
