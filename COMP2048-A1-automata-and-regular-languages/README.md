# COMP2048 Assignment 1

> **Archive note:** This assignment was imported into the COMP2048 course archive with its complete original Git history. The source files and submission record below are retained unchanged in purpose.

This repository contains my submission materials for COMP2048 (Theory of Computing), Assignment 1, Semester 1, 2026.

## Course Information

- Course: COMP2048 - Theory of Computing
- Assignment: Assignment 1
- Instructor: Dr. Kasra Khosoussi
- Due date: 27/03/2026, 4:00 PM

## Repository Structure

The main files in this repository are:

- A1-COMP2048.txt: Assignment questions and submission instructions.
- A1-COMP2048.pdf: Assignment specification in PDF format.
- SubmitFile/49109706_Assignment1.tex: LaTeX source for my solutions.
- SubmitFile/49109706_Assignment1.pdf: Compiled PDF submission output (ignored in Git by default).

Auxiliary LaTeX build artifacts are also generated under SubmitFile and are excluded by .gitignore.

## Contents Covered

The solution document addresses all five required problems:

1. DFA for number of 1s divisible by 3, plus generalization to divisibility by k.
2. Product construction DFA for even length and at least one 1.
3. Proof that every finite language is regular.
4. Proof that reversal of a regular language is regular.
5. Pumping Lemma proof that {a^n b^n c^n | n >= 0} is not regular.

## Build Instructions (LaTeX)

To compile the assignment PDF locally:

1. Open a terminal in the project root.
2. Change into the SubmitFile directory.
3. Run one of the following commands:

```powershell
cd SubmitFile
pdflatex 49109706_Assignment1.tex
```

or

```powershell
cd SubmitFile
latexmk -pdf 49109706_Assignment1.tex
```

The output PDF will be generated as SubmitFile/49109706_Assignment1.pdf.

## Submission Notes

- Submit a single correctly ordered PDF to Gradescope via Blackboard.
- Ensure each question is mapped to the correct pages in Gradescope.
- Keep solutions clear, legible, and logically structured.

## AI Usage Note

This assignment follows the course AI policy: AI use should be acknowledged, and the submitted work must be fully understood and defensible by the student.
