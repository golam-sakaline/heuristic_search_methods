

# ISE 571 — Final Term Project

## Reliability-Guided Hybrid Multi-Objective Optimization for Privacy-Constrained Traffic Sensor Selection Under Correlated Failures

### Authors

- Golam Sakaline
- Syed Md Sadman Rafid

Department of Industrial and Systems Engineering  
King Fahd University of Petroleum and Minerals (KFUPM)

## Project Overview

This project proposes a reliability-guided hybrid NSGA-II algorithm for multi-objective traffic sensor selection considering coverage loss, privacy exposure, infrastructure cost, and correlated sensor failures.


## Google Colab Notebooks

| Experiment | Notebook |
|---|---|
| Main optimization and algorithm benchmarking | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/golam-sakaline/heuristic_search_methods/blob/main/Final_Project/Main_Project.ipynb) |
| Hypervolume convergence analysis | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/golam-sakaline/heuristic_search_methods/blob/main/Final_Project/Measured_HV_Convergence_Standalone_Colab.ipynb) |


## Algorithms

- Guided-Hybrid (Proposed)
- NSGA-II
- SPEA2
- MOEA/D
- Binary MOPSO
- Random-Swap

## Benchmark Datasets

| Network | Nodes | Links | Candidate sensors |
|---|---:|---:|---:|
| Sioux Falls | 24 | 76 | 76 |
| Anaheim-100 | 416 | 914 | 100 |
| Anaheim-200 | 416 | 914 | 200 |

Data source: [Transportation Networks for Research](https://github.com/bstabler/TransportationNetworks)

## Execution Instructions

1. Open the main optimization notebook in Google Colab.
2. Set FINAL_MODE=False for quick verification.
3. Set FINAL_MODE=True to reproduce the paper experiments.
4. Run all cells sequentially.
5. Complete the final-mode main optimization before running the convergence notebook.
6. Use the same Google Drive account for both notebooks.

## Main Findings

- Hypervolume improvement: 1.09–1.87%.
- IGD+ reduction: 15.3–22.9%.
- Improved Pareto-front quality at a higher computational cost.
- Identification of privacy–resilience trade-offs under correlated sensor failures.
