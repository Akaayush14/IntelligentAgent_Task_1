# Adversarial Search Optimization in Connect 4

Player vs AI Connect Four for **STW6058CEM Intelligent Agents (Lesson 4)**.
The AI uses depth-limited **Minimax with Alpha-Beta pruning** and a custom **heuristic evaluation function**.

## What is implemented

| Part | Where (in `connect4.ipynb`) |
|---|---|
| Game engine (6x7 board, win detection, drawing) | Section 1 |
| **Module B**: `_score_window` and `heuristic` (center control, blocking opponent 3-in-a-rows, traps) | Section 2 |
| **Module A**: `minimax` with `alpha`/`beta` updates and `break` cutoffs (switchable with `prune=True/False`) | Section 3 |
| Correctness check: alpha-beta returns the exact same move and value as plain Minimax | Section 3.1 |
| **Q1**: Nodes Visited and Execution Time at depth 5, with vs without pruning, plus analysis | Section 4 |
| **Q2**: depth 4, 5 and 6 timing, plus deployment recommendation | Section 5 |
| Player vs AI (scripted demo and interactive buttons) | Section 6 |

## Installation

Requires **Python 3.10 or newer**.

```bash
# 1. Clone the repository
git clone <your-repo-url>
cd <your-repo-folder>

# 2. Create and activate a virtual environment
python -m venv .venv
# Windows (PowerShell):  .venv\Scripts\Activate.ps1
# Windows (cmd):         .venv\Scripts\activate.bat
# macOS / Linux:         source .venv/bin/activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Launch Jupyter
jupyter notebook connect4.ipynb
```

In VS Code: open `connect4.ipynb`, select the `.venv` interpreter as the kernel, then run the cells.

## Running the notebook

1. Open `connect4.ipynb`.
2. Choose **Kernel > Restart & Run All**. The whole notebook runs top to bottom without errors in about 1 to 2 minutes (the depth-5 minimax baseline and depth-6 benchmarks take the longest).
3. For the interactive game, scroll to Section 6. Click a column button (0 to 6) to drop a Red piece, and the AI (Yellow) replies. Use the slider to change the AI depth.

Timings in Q1 and Q2 depend on your machine. Node counts are deterministic.

## Project structure

```
connect4.ipynb    # notebook with code, outputs and analysis
requirements.txt  # dependencies
README.md
```

## Heuristic summary

- **Center control:** `+3` per AI piece in the middle column, `-3` per opponent piece.
- **Window scoring:** 4 of mine `+100`, 3 + 1 empty `+5`, 2 + 2 empty `+2`, **opponent 3 + 1 empty `-8` (blocking)**, opponent 2 + 2 empty `-1`.
- **Traps:** stacked threats `+300`, row-parity threats `+15`/`+3`, double playable threats or an immediate winning cell `+-40,000`/`+-50,000`.
