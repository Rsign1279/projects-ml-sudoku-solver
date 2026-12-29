# Sudoku Solver (Projects copy)

Reads a Sudoku image with OpenCV, recognises digits and solves it.

## Setup

Requires Python 3.10 or newer.

```bash
git clone https://github.com/Rsign1279/projects-ml-sudoku-solver.git
cd projects-ml-sudoku-solver
python3 -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

## Run

```bash
jupyter notebook SudokuSolver.ipynb
```

## Notes

- The notebook loads a trained digit model, `digits.h5`, which is not included. Train a 0-9 digit CNN in Keras and save it under that name.
- It reads `Sudoku.jpg` and writes cell crops to `ImagesSudoku/Digits/`. Create that folder first, and match the image file name's capitalisation on Linux.

## Files

- `SudokuSolver.ipynb`
