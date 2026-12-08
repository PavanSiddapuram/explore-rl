# Environment Setup

## Hardware and execution strategy

The introductory labs are CPU-friendly. A modest GPU is not required for bandits, tabular RL, CartPole or small MLP-based DQN/PPO experiments. The user's Quadro P2200 can be tested for supported PyTorch workloads, but do not make GPU availability a blocker. For larger models or language-model RL, use a suitable hosted GPU only after confirming the experiment needs it.

## Recommended stack

- Python 3.11 (use a clean virtual environment).
- NumPy, Matplotlib, PyTorch.
- Gymnasium for environment APIs.
- Stable-Baselines3 for trustworthy baselines.
- Box2D extra for LunarLander, if available in the current Gymnasium installation.

Create an environment:

### Windows PowerShell

```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
```

### Linux / macOS / WSL

```bash
python3.11 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
```

Install baseline dependencies:

```bash
python -m pip install numpy matplotlib torch gymnasium stable-baselines3
```

Optional classic-control and Box2D environments:

```bash
python -m pip install "gymnasium[classic-control,box2d]"
```

If Box2D installation fails, continue with CartPole and other environments already available. Do not block the entire course on LunarLander.

## Verify installation

```bash
python - <<'PY'
import sys
import gymnasium as gym
import numpy as np
import torch
import stable_baselines3 as sb3

print("Python:", sys.version)
print("Gymnasium:", gym.__version__)
print("NumPy:", np.__version__)
print("PyTorch:", torch.__version__)
print("CUDA available:", torch.cuda.is_available())
print("SB3:", sb3.__version__)

env = gym.make("CartPole-v1")
obs, info = env.reset(seed=7)
action = env.action_space.sample()
next_obs, reward, terminated, truncated, info = env.step(action)
print("Observation shape:", obs.shape)
print("Step:", reward, terminated, truncated)
env.close()
PY
```

On Windows PowerShell, if the heredoc syntax above is inconvenient, save the code to `verify_setup.py` and run `python verify_setup.py`.

## Gymnasium API reminder

The current interaction contract is:

```python
observation, info = env.reset(seed=seed)
observation, reward, terminated, truncated, info = env.step(action)
episode_done = terminated or truncated
```

- `terminated`: the environment's terminal condition was reached.
- `truncated`: the episode was cut off by an external limit, such as a time limit.
- Do not blindly treat both flags identically in value bootstrapping; understand the algorithm and the environment's time-limit semantics.

## Reproducibility

- Set Python, NumPy, framework and environment seeds where applicable.
- Record package versions with `python -m pip freeze > requirements-lock.txt` after the environment works.
- Save the exact training command and configuration.
- Use separate evaluation episodes and fixed evaluation seeds.
- Save plots and raw metrics, not only screenshots.

## Suggested source layout

Keep each lab self-contained and runnable. A suggested structure:

```text
src/
  common/
    seeding.py
    logging.py
    evaluation.py
  lab0_setup/
  lab1_tabular/
  lab2_dqn/
  lab3_policy_gradients/
  lab4_ppo/
  capstone/
outputs/
  lab0_setup/
  lab1_tabular/
  ...
```

This repository starts with the curriculum and empty source directory. Add code as each lab begins; avoid creating placeholder implementations that look complete but have not been tested.
