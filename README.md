# Operating Systems Lab: Linux Administration, CPU Scheduling and Process Management

A technical reference covering everyday Linux administration, hand-solved CPU scheduling problems (FCFS and non-preemptive SJF), storage inspection, process priority control, and a 30-question operating-systems concept review. The reference is typeset in LaTeX (black and white, pdfLaTeX, Overleaf-ready) and ships with a compiled PDF.

> **Read the PDF:** [`output/operating-systems-lab.pdf`](output/operating-systems-lab.pdf) (21 pages)

---

## Table of Contents

1. [Project Overview](#project-overview)
2. [Topics Covered](#topics-covered)
3. [Linux Commands and Concepts Demonstrated](#linux-commands-and-concepts-demonstrated)
4. [CPU Scheduling](#cpu-scheduling)
5. [Storage and Process Management](#storage-and-process-management)
6. [Concept Check (30 Questions)](#concept-check-30-questions)
7. [Verification and Corrections](#verification-and-corrections)
8. [Note on Simulated Terminal Screenshots](#note-on-simulated-terminal-screenshots)
9. [Repository Structure](#repository-structure)
10. [Technologies and Tools](#technologies-and-tools)
11. [Compiling on Overleaf](#compiling-on-overleaf)
12. [Compiling Locally](#compiling-locally)
13. [Trying the Commands Yourself](#trying-the-commands-yourself)

---

## Project Overview

The document is organised as a sequence of hands-on tasks. Each Linux task lists the exact commands, explains every command and option, and states how the result is verified. The scheduling task works through three process sets by hand, with decision traces, Gantt charts, and every turnaround and waiting time shown as arithmetic.

| Property | Value |
|---|---|
| Format | LaTeX source (`main.tex`) and compiled PDF |
| Length | 21 pages, A4 |
| Design | Strictly black and white, monospace listings, monochrome TikZ Gantt charts |
| Engine | pdfLaTeX (no XeLaTeX or LuaLaTeX required) |
| Scenario | Setting up and administering a shared project workspace (`Project_Hub`) on a Linux server |

---

## Topics Covered

| Section | Topic | What it demonstrates |
|---|---|---|
| Task 1 | Build and manage a project workspace | Directory trees, file creation, redirection, copy/move/rename, `find`, `wc` |
| Task 2 | Search, text processing and verification | `grep`, `head`, `tail`, empty and largest files, tree views |
| Task 3 | Users, groups, permissions and ownership | `id`, `groupadd`, `usermod`, `chmod`, `chgrp`, octal and symbolic modes |
| Task 4 | CPU scheduling (FCFS and non-preemptive SJF) | Three practice sets with idle time and burst-time ties |
| Tasks 5 and 6 | Disks, partitions, mounts and process control | `lsblk`, `df`, `findmnt`, `ps`, `renice`, `kill` |
| Task 7 | Concept check | All 30 questions with answers, in four groups (A to D) |
| Section 9 | Self-assessment and readiness checklist | Rating matrix and six-item checklist |

---

## Linux Commands and Concepts Demonstrated

### Files and directories (Tasks 1 and 2)

| Command | Purpose |
|---|---|
| `pwd`, `ls -la` | Show the working directory; long listing including hidden files |
| `mkdir -p dir/{a,b,c}` | Create nested directories using brace expansion |
| `printf`, `echo -e` | Create files with multi-line content |
| `>` and `>>` | Overwrite versus append redirection |
| `cat` | Display file contents |
| `cp`, `mv` | Copy, back up, move and rename |
| `find -name`, `find -type f -empty` | Locate files by name pattern and by emptiness |
| `wc -lwc` | Count lines, words and bytes |
| `grep -rn` | Recursive search with file names and line numbers |
| `head -n`, `tail -n` | First and last lines of a file |
| `ls -lhS` | Sort by size to find the largest file |
| `tree`, `find ... \| sort` | Directory structure, with a fallback when `tree` is missing |

### Users, groups and permissions (Task 3)

| Command | Purpose |
|---|---|
| `id`, `groups` | Identity, primary group, supplementary groups |
| `sudo groupadd`, `sudo usermod -aG` | Create a group and append a user to it |
| `getent group` | Verify group existence and membership |
| `chmod` (octal) | Set permission bits; verified with `ls -l` / `ls -ld` after each change |
| `chgrp`, `chown` | Change group or owner |
| `stat` | Inspect octal and symbolic modes |

Permission modes worked through in the document:

| Octal | Binary | Symbolic | Meaning |
|---|---|---|---|
| 750 (dir) | `111 101 000` | `drwxr-x---` | Owner full; group read/enter; others none |
| 600 | `110 000 000` | `-rw-------` | Owner read/write only |
| 644 | `110 100 100` | `-rw-r--r--` | Owner read/write; group and others read |
| 400 | `100 000 000` | `-r--------` | Owner read only |
| 755 | `111 101 101` | `-rwxr-xr-x` | Owner full; group and others read/execute |

Each digit is the sum of read `4`, write `2`, execute `1`, in the order owner, group, others.

### Concepts reinforced

- Absolute versus relative paths; hidden files (leading dot)
- Copy versus move versus rename
- Primary versus supplementary groups; `/etc/passwd`, `/etc/shadow`, `/etc/group`
- What `x` means on a directory; why `777` is dangerous
- `chmod` versus `chown` versus `chgrp`

---

## CPU Scheduling

Task 4 uses these formulas:

```
TAT = CT - AT
WT  = TAT - BT
Average WT  = (sum of all WT)  / n
Average TAT = (sum of all TAT) / n
```

- **FCFS:** run processes strictly in order of arrival.
- **Non-preemptive SJF:** whenever the CPU is free, choose the *arrived* process with the smallest burst; it runs to completion. If nothing has arrived, the CPU idles.
- **Tie rule:** equal burst times are broken by earlier arrival.

### Workloads

| Set | Processes (AT/BT) | Special feature |
|---|---|---|
| A | P1 0/6, P2 2/4, P3 3/1, P4 5/7, P5 6/2, P6 8/3 | Six processes; short jobs arrive behind a long one |
| B | P1 0/7, P2 1/3, P3 2/4, P4 4/1, P5 5/5 | Solved without a template |
| C | P1 2/4, P2 3/3, P3 4/5, P4 5/3, P5 6/6 | CPU idle at `t=0..2` and a burst tie (P2 vs P4) |

### Results

| Set | FCFS Avg WT | FCFS Avg TAT | SJF Avg WT | SJF Avg TAT |
|---|---|---|---|---|
| A | 6.83 | 10.67 | 4.33 | 8.17 |
| B | 6.80 | 10.80 | 5.80 | 9.80 |
| C | 5.60 (added) | 9.80 (added) | 5.20 | 9.40 |

Gantt charts for each schedule:

```
Set A, FCFS: | P1 0-6 | P2 6-10 | P3 10-11 | P4 11-18 | P5 18-20 | P6 20-23 |
Set A, SJF : | P1 0-6 | P3 6-7 | P5 7-9 | P6 9-12 | P2 12-16 | P4 16-23 |
Set B, FCFS: | P1 0-7 | P2 7-10 | P3 10-14 | P4 14-15 | P5 15-20 |
Set B, SJF : | P1 0-7 | P4 7-8 | P2 8-11 | P3 11-15 | P5 15-20 |
Set C, SJF : | Idle 0-2 | P1 2-6 | P2 6-9 | P4 9-12 | P3 12-17 | P5 17-23 |
Set C, FCFS: | Idle 0-2 | P1 2-6 | P2 6-9 | P3 9-14 | P4 14-17 | P5 17-23 |
```

Key observations:

- **Set A:** SJF lowers average WT by 2.50 time units (6.83 to 4.33) by running P3, P5 and P6 before the long job P4. This illustrates the **convoy effect** under FCFS.
- **Set B:** SJF improves average WT by 1.00 (6.80 to 5.80) by running the 1-unit job P4 as soon as P1 finishes.
- **Set C:** At `t=6`, P2 and P4 both have burst 3; P2 wins because it arrived earlier. SJF still wins, but by a smaller margin because burst times are similar.
- **Trade-off:** SJF minimises average waiting time but can **starve** long jobs if short ones keep arriving.

The PDF shows the full decision trace (available set and reason for each pick) and every per-process calculation, for example `TAT = CT - AT = 23 - 8 = 15`.

---

## Storage and Process Management

### Disks, partitions and mounts (Task 5, inspection only)

| Goal | Command |
|---|---|
| List disks, partitions, sizes | `lsblk` |
| File-system type, label, UUID | `lsblk -f`, `blkid` |
| Usage per mounted file system | `df -hT` |
| What is mounted where | `findmnt`, `findmnt -o SOURCE,TARGET` |
| Mount options (`ro` / `rw`) | `findmnt -o TARGET,OPTIONS /` |

Concepts: partition versus file system, why a **UUID** is more reliable than `/dev/sda1`, mount points, and read-only versus read-write mounts.

### Process monitoring and priority (Task 6)

| Goal | Command |
|---|---|
| Highest memory consumer | `ps aux --sort=-%mem \| head -n 3` |
| Start a harmless background job | `sleep 600 &` |
| View PID, priority, nice value | `ps -o pid,pri,ni,cmd -p <PID>` |
| Lower a process's priority | `renice -n 10 -p <PID>` |
| Terminate and verify | `kill <PID>`, then `ps -p <PID>` |

Concepts: nice values range from `-20` (highest priority) to `19` (lowest); a higher nice value gets less CPU time under contention; `kill` sends SIGTERM (15) while `kill -9` sends SIGKILL (9); process states R, S, T and Z.

> **Safety:** the storage task only inspects the system. Nothing is formatted, repartitioned or unmounted, and `renice`/`kill` are used only on a process you started yourself.

---

## Concept Check (30 Questions)

All 30 questions are answered in the PDF, grouped as:

| Group | Questions | Theme |
|---|---|---|
| A. Files and text | 1 to 8 | Paths, `cp`/`mv`, redirection, `ls`, `wc`, `grep`, hidden files, `find` vs `grep` |
| B. Users and permissions | 9 to 16 | Groups, account files, `sudo`, `rwx`, octal conversion, directory `x`, `chmod`/`chown`/`chgrp`, `777` |
| C. CPU scheduling | 17 to 22 | Why schedule, timing definitions, convoy effect, starvation, SJF optimality, preemption |
| D. Storage and processes | 23 to 30 | Partitions, file systems, UUIDs, mounting, `ro`/`rw`, process vs program, nice, `kill` vs `kill -9` |

Section 9 of the document adds a self-assessment matrix and a six-item readiness checklist.

---

## Verification and Corrections

All Linux commands, permission conversions and scheduling calculations were rechecked. Scheduling tables were generated and compared programmatically against the source values.

| Item | Finding | Resolution |
|---|---|---|
| `wc -lwc` on `project_readme.txt` | Source reported `4 9 48`; the file content gives **4 lines, 10 words, 58 bytes** | Corrected with a worked table in the PDF |
| File sizes in the Task 2 and Task 3 screenshots | Reported 48 / 45 / 44 bytes; contents give 58 / 48 / 48 | Noted; the conclusion (largest file is `project_readme.txt`) is unchanged |
| Task 1 summary wording | Backup and move descriptions were ambiguous | Reworded per subtask |
| `wc -c` | Counts bytes, not characters | Clarified in Q5 (`-m` counts characters) |
| Task 4 (Sets A, B, C) | No errors | All start, completion, TAT, WT and average values verified |
| Additions | Set B comparison, Set C FCFS schedule, SJF decision traces for B and C | Labelled "added" in the PDF |

---

## Note on Simulated Terminal Screenshots

The four terminal screenshots in `figures/` (Tasks 1, 2, 3, and 5 and 6) are **illustrative simulations** of the WebTerm Linux Free interface, watermarked `SIMULATED OUTPUT`. They are structured mock-ups, **not records of real command execution**.

- The commands shown are valid and can be run as written.
- Some values in the mock-ups (for example byte counts) do not exactly match what real commands would print; these are called out in the PDF.
- Commands for sub-tasks that the screenshots do not cover are provided in the PDF without any claimed output.
- For genuine evidence, run the commands in a local Linux terminal or WSL and capture the output (for example with `script task1.log`).

---

## Repository Structure

```text
Operating-Systems-Lab/
├── README.md                          # this file
├── main.tex                           # complete LaTeX source (single file)
├── .gitignore                         # ignores LaTeX build artefacts
├── figures/
│   ├── task1.png                      # Task 1 simulated terminal
│   ├── task2.png                      # Task 2 simulated terminal
│   ├── task3.png                      # Task 3 simulated terminal
│   └── task5-6.png                    # Tasks 5 and 6 simulated terminal
└── output/
    └── operating-systems-lab.pdf      # compiled document
```

---

## Technologies and Tools

| Tool | Use |
|---|---|
| LaTeX (pdfLaTeX) | Document typesetting |
| `listings` | Monospace command blocks |
| `longtable`, `tabularx`, `booktabs` | Tables |
| TikZ | Black-and-white Gantt charts (custom `\ganttchart` macro) |
| `tcolorbox` | Black-and-white note boxes |
| `amsmath`, `amssymb` | Formulas and calculations |
| `fancyhdr`, `titlesec`, `caption` | Page footer, headings, figure captions |
| Linux (Ubuntu, Fedora, Kali or WSL) | Where the commands are meant to be run |

All packages are part of standard TeX Live and are available on Overleaf.

---

## Compiling on Overleaf

1. Download this repository as a ZIP (**Code → Download ZIP**).
2. On Overleaf choose **New Project → Upload Project** and select the ZIP.
3. Set the main document to `main.tex` (**Menu → Main document**).
4. Set the compiler to **pdfLaTeX** (**Menu → Compiler**).
5. Click **Recompile**. Compile twice if bookmarks or cross-references look stale.

## Compiling Locally

Requires a TeX distribution (TeX Live, MiKTeX or MacTeX) with the packages listed above.

```bash
# recommended
latexmk -pdf main.tex

# or manually (run twice for references)
pdflatex main.tex
pdflatex main.tex
```

Copy the result to `output/operating-systems-lab.pdf` if you want to keep the repository copy current:

```bash
cp main.pdf output/operating-systems-lab.pdf
```

Clean up build files:

```bash
latexmk -c
```

---

## Trying the Commands Yourself

A quick start for reproducing the Task 1 workspace on any Linux system or WSL:

```bash
mkdir -p Project_Hub/{Design,Backend,Testing,Docs}

printf "Header Layout\nNavigation Bar\nColor Palette\n"      > Project_Hub/Design/wireframes.txt
echo -e "GET /api/users\nPOST /api/login\nDELETE /api/item"   > Project_Hub/Backend/api_notes.txt
echo -e "TC01: Login pass\nTC02: Invalid pw\nTC03: Timeout"   > Project_Hub/Testing/test_cases.txt
printf "Project Hub Docs\nSetup Guide\nVersion 1.0\n"         > Project_Hub/Docs/readme.txt

echo "Updated Dec 2026" >> Project_Hub/Docs/readme.txt
mv Project_Hub/Docs/readme.txt Project_Hub/Docs/project_readme.txt
wc -lwc Project_Hub/Docs/project_readme.txt     # expect: 4 10 58
```

Tip: record your own session with `script task1.log` before you start and `exit` when finished.
