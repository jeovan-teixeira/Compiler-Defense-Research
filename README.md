# An Evaluation of the Security and Performance Impact of Compiler-Based and Linker-Based Hardening

## Overview

This repository contains the source code, experimental data, and supporting materials for a research project I started for the UCF class CAP 5150.

The purpose of this research is to evaluate how compiler and linker security options affect the exploitability of vulnerable programs and the performance overhead introduced by these defenses.

The experiments examine three common software vulnerabilities:

- **Stack-Based Buffer Overflow:** Overwriting stack memory beyond the allocated buffer.
- **Heap-Based Buffer Overflow:** Writing beyond an allocated heap memory region.
- **Format String Vulnerability:** Exploiting improperly handled user-controlled format strings to access memory.

The research compares multiple compiler configurations to determine which security mechanisms are effective against each vulnerability and how these mechanisms affect compilation time, executable size, and runtime performance.

## Experimental Environment

The experiments were conducted using two virtual machines configured within an isolated VirtualBox internal network.

| Component | Configuration |
|---|---|
| Attacker Machine | Kali Linux 2026.3 |
| Victim Machine | Fedora Workstation 45 |
| Virtualization | Oracle VirtualBox |
| Network Configuration | Internal Network |
| Compiler | GCC |
| Network Testing | Netcat |

The victim machine hosts vulnerable C programs that listen for incoming TCP connections. The attacker machine connects to these programs to conduct controlled security tests.

All experiments are performed within the isolated virtual environment.

## Compiler Configurations

Seven different compiler configurations were evaluated to measure the effectiveness of various security mechanisms.

| Configuration | Security Mechanisms |
|---|---|
| `No_Flags` | Default GCC compilation |
| `C0_baseline` | No compiler hardening |
| `C1_canary` | Stack Canaries |
| `C2_nx` | Non-Executable Stack (NX) |
| `C3_pie_nx` | Position Independent Executable (PIE) + NX |
| `C4_hardened` | Stack Canaries + PIE + NX + RELRO |
| `C5_full` | Stack Canaries + PIE + NX + RELRO + FORTIFY_SOURCE |

These configurations allow the experiments to compare individual defenses against combinations of multiple security mechanisms.


## Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/jeovan-teixeira/Compiler-Defense-Research.git
   ```

2. Navigate into the repository:

   ```bash
   cd Compiler-Defense-Research
   ```

3. Configure an isolated testing environment using two virtual machines.

4. Ensure the attacker and victim machines can communicate over the configured internal network.

5. Review the compiler configurations and experimental notes in `Notes.txt`.

6. Review the source code and experiment scripts in their respective directories before running the experiments.


## Research Paper

The complete research methodology, experimental results, analysis, and conclusions can be found in:

[`Final_Project.pdf`](Final_Project.pdf)
