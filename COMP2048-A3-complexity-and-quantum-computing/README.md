# COMP2048 Assignment 3: Complexity Theory and Quantum Computing

This directory contains my Semester 1, 2026 submission materials for COMP2048 (Theory of Computing), Assignment 3.

## Scope

The assignment has two parts:

1. A complexity-theory problem set.
2. A quantum-computing lab implemented in a Jupyter notebook.

## Directory Structure

- `A3-COMP2048.pdf` and `A3-COMP2048.txt` contain the assignment material and instructions.
- `SubmitFile/` contains the main LaTeX document and separate Part I and Part II sources.
- `Code/COMP2048_self.ipynb` contains the completed quantum-computing lab notebook.
- `Code/Original/QuantumComputingLab_forStudents.ipynb` retains the supplied starter notebook.

## Run the Quantum Notebook

The completed notebook imports NumPy, Matplotlib, Qiskit, Qiskit Aer, and QuTiP. In a dedicated Python environment, install the declared packages and start Jupyter:

```powershell
python -m pip install numpy matplotlib qiskit qiskit-aer qutip jupyter
jupyter notebook Code/COMP2048_self.ipynb
```

Package versions are not pinned because the source coursework repository did not include an environment lockfile. Reproducibility on a contemporary environment therefore depends on the compatibility of installed Qiskit and QuTiP versions.

## Build Instructions

Compile the main LaTeX document locally:

```powershell
cd SubmitFile
pdflatex 49109706_Assignment3.tex
```

## Archive Note

This assignment was imported into the COMP2048 course archive without squashing its original history. Its source repository remains unchanged, and the imported commit graph is retained in the archive `main` history.
