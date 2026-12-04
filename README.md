# PROPEL-PSO

Experimental data for the manuscript:

**The source code will be released upon acceptance.** Until then, this repository publishes the records behind the results in the paper.

---

## Contents

```
data/
├── CEC/     # CEC2017 (50-D, 100-D) and CEC2022 (20-D) per-run convergence data
├── log/     # training log and configuration of the RL parameter controller
├── path/    # multi-UAV path-planning records, S1–S6 × 2/3/4 UAVs
└── paths_view/  # trajectory visualizations of the compared algorithms (PDF)
```

- **CEC**: one sheet per function (29 functions for CEC2017, f2 excluded; f1–f12 for CEC2022), one row per run (35 runs), columns from initialization to 100% FES. Raw runs only — means, standard deviations and test statistics in the paper are computed from them.
- **Path**: per scenario and UAV count, a text file with the cost, feasibility check, constraint violation and full waypoint coordinates of every round.
- **Log**: the training configuration and per-round records of the reinforcement-learning controller.
- **paths_view**: trajectory plots of six compared algorithms, each for 2/3/4 UAVs in top and side view, one PDF per case.


