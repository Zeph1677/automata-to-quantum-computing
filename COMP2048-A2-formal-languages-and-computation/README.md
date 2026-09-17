# COMP2048 Assignment 2: Formal Languages and Computation

This directory contains my Semester 1, 2026 submission materials for COMP2048 (Theory of Computing), Assignment 2.

## Topics Covered

The assignment addresses five areas of computation theory:

1. Context-free grammars.
2. Pushdown automata.
3. Turing machines.
4. Turing-decidability and Turing-recognisability.
5. Cellular automata.

## Directory Structure

- `A2-COMP2048.pdf` and `A2-COMP2048.txt` contain the assignment material and instructions.
- `SubmitFile/49109706_Assignment2.tex` is the LaTeX source for the submitted solutions.
- `plot/` contains diagrams used in the solution document, including a Draw.io source file.

## Build Instructions

Compile the solution PDF locally from this directory:

```powershell
cd SubmitFile
pdflatex 49109706_Assignment2.tex
```

Alternatively, use `latexmk -pdf 49109706_Assignment2.tex` where `latexmk` is available.

The LaTeX source uses standard mathematical typesetting and TikZ packages. The generated PDF is intentionally not tracked by the assignment's `.gitignore` rules.

## Archive Note

This assignment was imported into the COMP2048 course archive without squashing its original history. Its source repository remains unchanged, and the imported commit graph is retained in the archive `main` history.
