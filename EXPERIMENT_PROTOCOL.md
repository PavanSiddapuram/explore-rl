# Experiment and Evaluation Protocol

RL results are stochastic and sensitive to implementation details. This protocol applies to all labs and the capstone.

## 1. Define the question before running

Write one sentence describing the hypothesis. Example: "Removing the target network will increase instability in this DQN setup." Identify the one variable being changed and the metrics that could support or contradict the hypothesis.

## 2. Separate training from evaluation

- Training episodes are for learning and diagnostics.
- Evaluation uses a frozen policy with exploration disabled where appropriate.
- Do not update model parameters during evaluation.
- Use the same evaluation protocol for competing methods.
- Report the number of evaluation episodes and environment conditions.

## 3. Seeds and uncertainty

- At least 3 independent seeds for exploratory comparisons.
- Prefer 5 or more seeds for claims or capstone reporting.
- Show individual runs or a mean with dispersion (standard deviation, standard error or confidence interval—state which).
- Do not select and report only the best seed.
- If compute prevents the preferred number of seeds, label results preliminary.

## 4. Change one factor at a time

For an ablation, keep environment, training budget, architecture, optimizer and evaluation protocol fixed while changing the target component. If interactions are being studied, use an explicit small factorial design and explain it.

## 5. Record enough to reproduce

Every run should capture:
- run ID and timestamp;
- git commit / code revision;
- command and full configuration;
- random seed;
- Python and library versions;
- environment ID and relevant wrappers;
- total environment steps and wall-clock time;
- training and evaluation metrics;
- model checkpoint path;
- termination/truncation semantics;
- notes on anomalies and interventions.

## 6. Suggested metrics

| Metric | Interpretation |
|---|---|
| Mean evaluation return | Primary task performance for many reward-based environments |
| Success rate | Fraction of evaluation episodes meeting a task success condition |
| Episode length | Can reveal efficiency or failure behavior; interpret with reward |
| Environment steps to threshold | Sample efficiency |
| Wall-clock time | Practical compute cost |
| Across-seed dispersion | Sensitivity / reliability |
| Constraint violations / safety metrics | Required when task has constraints |
| Generalization performance | Performance under held-out seeds, initial states or dynamics |

No single metric is sufficient for every problem. Choose metrics that reflect the task, not just what is easy to log.

## 7. Baselines

Include at least one:
- random policy;
- simple heuristic or rule-based controller;
- established implementation (e.g. SB3) when supported.

A policy that beats random but loses to a trivial heuristic has not solved the problem.

## 8. Learning curves

- Plot evaluation return against environment steps, not only episode number, when comparing sample efficiency.
- Smooth only for visualization; retain raw points.
- Make seed aggregation and smoothing window explicit.
- Include uncertainty bands when enough runs exist.
- Never hide failed runs without documenting why they were excluded.

## 9. Debugging checklist

When an agent does not learn, inspect in this order:
1. Environment API, reset and action validity.
2. Reward sign, scale and reward timing.
3. Correct terminal and truncation handling.
4. Tensor shapes, dtypes, device and finite values.
5. Gradient flow, loss and optimizer updates.
6. Log-probabilities, action distributions and clipping.
7. Advantage/return normalization.
8. Replay sampling and target computation.
9. Evaluation mode and exploration behavior.
10. Hyperparameters—only after correctness checks.

## 10. Report honestly

Separate:
- what was observed;
- what you infer;
- what remains uncertain;
- what would falsify the interpretation.

A plot is evidence of one experimental setup, not proof that an algorithm always behaves that way.
