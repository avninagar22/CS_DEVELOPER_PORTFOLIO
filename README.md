# CSE103 Lab & Assignment Portfolio

**Student:** Avni Nagar  
**Roll No.:** 2601201029  
**Programme:** BCA (AI & Data Science), Semester 1 (Batch 2026–2029)  
**Institution:** K.R. Mangalam University, Gurugram, Haryana  
**Course:** CSE103 (Programming, Linux & Git Foundations)[cite: 43, 46, 51, 52]

---

## Overview

This combined README compiles the work, scripts, exercises, and notes across the submitted **CSE103** lab records and coursework documents—spanning Linux command-line navigation and text processing, Bash scripting and debugging, Git and GitHub workflows, REST API querying with `curl` and `jq`, system/storage inspection, algorithm and flowchart design, compilation vs. interpretation, and developer portfolio/resume preparation[cite: 1, 16, 22, 30, 36, 41, 43, 55, 65, 69, 73].

---

## Contents Summary

| Module / Lab | Topic | Key Files, Commands & Deliverables |
| :--- | :--- | :--- |
| **Lab 2 — Q2.1** | Linux Directory & File Management | `pwd`, `mkdir -p`, `ls -la`, `ls -R`, `cd`, `touch`, `echo`, `cp`, `mv`, `rm`, `rm -r`, `rmdir`, hidden files (`.hidden_config`)[cite: 55, 56, 57] |
| **Lab 2 — Q2.2** | Linux Text-Processing Commands | `students.txt` queries using `cat`, `head`, `tail`, `wc`, `grep`, `sort`, `cut`, `uniq`, `sed`, `awk`, and pipes (`\|`)[cite: 36, 37, 38, 39] |
| **Lab 2 — Q2.4** | Bash Variables, Loops, Conditionals & Functions | `script1_hello.sh`, `script2_loops.sh`, `script3_functions.sh` (even/odd check, powers of 2, prime check with/without CLI args)[cite: 65, 66, 67] |
| **Lab 2 — Q2.5** | Bash Automation Scripts | `script4_backup.sh` (`.tar.gz` backup & log), `script5_organizer.sh` (sort by extension), `script6_sysreport.sh` (CPU, RAM, disk, top processes, uptime)[cite: 69, 70, 71] |
| **Lab 2 — Q2.6** | Bash Debugging & Defensive Scripting | `buggy_script.sh`, trace mode (`bash -x`), `fixed_script.sh`, `defensive_script.sh` (`set -e`, `set -u`, `set -o pipefail`, argument/file checks)[cite: 73, 74] |
| **Lab 3** | Git Workflows & REST API Querying | `git init`, `git config`, `.gitignore`, `git remote`, `git add`/`commit`/`push`/`pull`, merge conflicts, `curl` & `jq` on JSONPlaceholder / GitHub API[cite: 1, 5, 7, 8, 9, 16, 17, 19, 21] |
| **Lab 4 — Q4.2–Q4.6** | Developer Portfolio, Resume, Tracker & Roadmap | Single-page ATS resume (`my_resume_v1.pdf`), repo layout (`src/`, `tests/`, `docs/`), `PROGRESS.md`, `LEARNING_ROADMAP.md`, GitHub Pages (`index.html`), viva outline[cite: 43, 47, 50, 51, 52, 53] |
| **System & Storage** | Windows System & Storage Inspection | System specs (12th Gen Intel Core i5-12450HX, 16 GB DDR5 RAM, 477 GB NVMe SSD, RTX 3050), Task Manager PIDs, `Storage_Analysis` folder properties & Disk (`C:`) usage[cite: 22, 23, 24, 25, 26, 28] |
| **Algorithms & Theory** | Flowcharts, Dry Runs & Language Execution | Largest of three numbers, prime check, factorial ($0! = 1$, $5! = 120$); comparative study of compilation (C) vs. interpretation/bytecode runtime (Python)[cite: 30, 32, 34, 41] |

---

## Detailed Breakdown

### 1. Linux Navigation & Text Processing (Lab 2 — Q2.1 & Q2.2)
* **Directory & File Operations:** Created structured lab folders under `~/cse103_lab/LAB2/` (`project1/src`, `project1/docs`, `project2`), navigated using relative (`..`) and absolute paths, copied/moved/renamed files, created hidden dot-files, and removed empty or populated directories[cite: 55, 56, 57].
* **Text Processing on `students.txt`:** Processed an 8-student dataset (`Alice`, `Bob`, `Carol`, `Dave`, `Eve`, `Frank`, `Grace`, `Hank` across `CSE`, `AIML`, and `Cyber` streams) to filter records (`grep`), sort numerically by marks (`sort -t',' -k3 -rn`), extract and count departments (`cut`, `sort`, `uniq -c`), replace text (`sed`), and compute averages/top scores (`awk`)[cite: 36, 37, 38, 39].

### 2. Bash Shell Scripting & Debugging (Lab 2 — Q2.4, Q2.5 & Q2.6)
* **Core Scripting (`script1_hello.sh` – `script3_functions.sh`):** Practiced variables, timestamps, `for` and `while` loops, arithmetic expansion, conditionals, functions (`is_prime`), and command-line arguments (`$#`, `$@`)[cite: 65, 66, 67].
* **Automation (`script4_backup.sh` – `script6_sysreport.sh`):** Built timestamped archive backups with log output and old-backup cleanup, a file organizer grouping files by extension, and a system health summary script[cite: 69, 70, 71].
* **Debugging & Safety (`buggy_script.sh` – `defensive_script.sh`):** Identified syntax, quoting, loop, and arithmetic mistakes using `bash` and `bash -x`, fixed them in `fixed_script.sh`, and added strict mode flags (`set -e`, `set -u`, `set -o pipefail`) plus input/file checks in `defensive_script.sh`[cite: 73, 74].

### 3. Git, GitHub & API Interaction (Lab 3)
* **Version Control:** Initialized local repositories on the `main` branch, configured `user.name`, `user.email`, and `init.defaultBranch`, created `.gitignore` rules, linked remote GitHub repositories (`cse103-lab-LAB3`), pushed/pulled commits, inspected diffs and logs, and resolved merge conflicts[cite: 1, 2, 3, 4, 5, 7, 8, 9, 10, 11, 12, 19].
* **API & JSON Queries:** Used `curl` and `jq` to fetch, format, filter, and count JSON posts, users, and comments from `jsonplaceholder.typicode.com`, save `users.json`, and inspect HTTP status responses such as `404 Not Found` and `401 Unauthorized`[cite: 16, 17, 18, 21].

### 4. Algorithms, Flowcharts & Language Execution
* **Algorithms & Dry Runs:** Documented step-by-step algorithms, standard flowchart symbols, and dry-run tables for finding the largest of three numbers, checking prime numbers up to $\sqrt{N}$ ($i \times i \le N$), and computing factorials[cite: 30, 31, 32, 33, 34].
* **Compilation vs. Interpretation:** Compared ahead-of-time compilation (preprocessor, compiler, assembler, linker producing native executables, e.g., C) with runtime/bytecode execution (parsing/bytecode compilation and virtual machine/JIT execution, e.g., Python)[cite: 41, 42].

### 5. System Inspection & Portfolio Deliverables (Lab 4)
* **System & Storage Snapshots:** Recorded hardware and OS details (12th Gen Intel Core i5-12450HX, 16 GB DDR5 RAM, 477 GB NVMe SSD, NVIDIA GeForce RTX 3050), active Task Manager processes/PIDs, `Storage_Analysis` folder attributes, and `Disk (C:)` usage[cite: 22, 23, 24, 25, 26, 28].
* **Portfolio & Career Readiness:** Prepared a single-page ATS resume (`my_resume_v1.pdf`), standardized repository structure (`src/`, `tests/`, `docs/`), tracked HackerRank, LeetCode, and freeCodeCamp progress (`PROGRESS.md`), outlined a six-semester roadmap (`LEARNING_ROADMAP.md`), deployed a GitHub Pages site (`index.html`), and structured an 8–10 minute viva presentation[cite: 43, 47, 50, 51, 52, 53].

---

## Pre-Submission Notes

Before final submission, double-check the lab PDFs for minor copy/paste or formatting slips—such as missing closing quotes/brackets in a few Bash snippets, stray command typos (`tee a`, `du-sh`, `free-hawk`, `PID:%-65`), or differing GitHub usernames/URLs across lab sheets—and replace placeholder outputs where actual run output is expected[cite: 37, 43, 47, 50, 52, 57, 65, 69, 70, 71, 74].
