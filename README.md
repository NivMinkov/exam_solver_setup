# exam_solver_setup

Portable guidelines for writing **"פתרון מלא"** (full, step-by-step) exam solutions with an AI assistant:
one PDF per exam question, built from the course's numbered formula sheet, written for a reader who needs
every step spelled out.

**The file:** [`EXAM_SOLUTION_GUIDELINES.txt`](EXAM_SOLUTION_GUIDELINES.txt) &nbsp;·&nbsp; current version: **rev G (2026-12-08)**.
The version and the full change log are at the top of the file.

## How to use it in a new course

Point the assistant at this repository at the start of the work, for example:

> Read https://github.com/NivMinkov/exam_solver_setup/blob/main/EXAM_SOLUTION_GUIDELINES.txt and follow it to solve the exams in this folder.

or copy the file into the course's exam folder.

## What it covers

- Structure of every solution: exam screenshot, the data with units, a target box ("what exactly are we computing"),
  a chronological plan, formula cards repeated at every use, tiny steps, unit checks, grading notes, check against the key.
- Multiple-choice ("American") questions (§2.j).
- Hebrew right-to-left typesetting of inline math in HTML → PDF (the bidi "isolate" build pass and its known edge cases).
- Rendering rules (stretching brackets, big operators), screenshots, an automatic QA pass and a final checklist.
- Documents built on top of the solutions: breakdowns, practice marathons, the numbered formula sheet, relative PDF links (§11).

## Updating

When a lesson is learned, add it to the file, bump the version (rev G → rev H) with a dated "Changes in" entry at the top,
and commit. Course-specific rules stay in a separate copy of the file in that course (its own section), not here.
