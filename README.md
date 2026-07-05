# N-Queens Algorithm Analysis

A comparative performance study of three classic algorithmic approaches to the N-Queens problem, implemented and benchmarked in a Jupyter notebook.

## Overview

This project implements and empirically compares three algorithms for solving the N-Queens problem (placing N chess queens on an N×N board so that no two queens attack each other), for board sizes N = 2 to 12:

- **Backtracking** — exhaustive search with constraint checking
- **Branch and Bound** — backtracking with pruning via tracked column/diagonal attack sets
- **Dynamic Programming (bitmask)** — counts solutions using bitmask state transitions

For each algorithm, the notebook records the number of solutions and execution time per board size, then visualizes and compares the three approaches on the same time-vs-N chart (log scale).

## Technologies used

- Python 3
- pandas
- matplotlib

## Project structure

```
n_queens_analysis.ipynb   # Full analysis: implementations, benchmarks, and plots
```

## Running it

This notebook was originally authored in Google Colab, so the first cell mounts Google Drive — that cell isn't needed for this analysis (no external files are read) and will fail outside Colab. Skip it if running locally.

1. Install dependencies:
   ```
   pip install pandas matplotlib notebook
   ```
2. Launch Jupyter and open the notebook:
   ```
   jupyter notebook n_queens_analysis.ipynb
   ```
3. Run all cells except the first (Google Drive mount).

## Known limitations

- Only benchmarked up to N=12; larger boards were not tested.
- Written for/tested in Google Colab; the Drive-mounting cell needs to be skipped for local use.

## Future improvements

- Extend benchmarks to larger N and add a more efficient bitwise backtracking baseline.
- Package the algorithms as reusable functions/module rather than notebook-only code.
