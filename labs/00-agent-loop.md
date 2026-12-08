# Lab 0 — The Agent–Environment Loop

**Timebox:** 1–2 hours. **Environment:** `CartPole-v1`. **Libraries:** Gymnasium, NumPy, Matplotlib.

## Read

- [Spinning Up: Key Concepts](https://spinningup.openai.com/en/latest/spinningup/rl_intro.html)
- [Gymnasium CartPole](https://gymnasium.farama.org/environments/classic_control/cart_pole/)

## Build before viewing examples

Write a script that:
1. Creates CartPole.
2. Resets with a known seed.
3. Chooses random valid actions.
4. Steps the environment until `terminated or truncated`.
5. Accumulates return and episode length.
6. Repeats for many episodes and logs metrics.
7. Renders one episode separately (close the window/environment cleanly).

## Questions

- What is the difference between observation and hidden environment state?
- What does a policy map from and to?
- Why is episode return different from immediate reward?
- Why does Gymnasium return both `terminated` and `truncated`?
- What does a random baseline tell us—and what does it not tell us?

## Deliverables

- `random_agent.py`
- CSV or JSON episode log.
- Plot of return by episode.
- A short README explaining the loop and API semantics.

## Completion gate

Without notes, explain the data flow for one step: observation → action → next observation/reward/end flags. Do not proceed by merely copying a tutorial.
