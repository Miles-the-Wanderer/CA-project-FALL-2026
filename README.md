# 16-Bit Register-File Processor (CSL 327 — Computer Architecture Lab CCP)

**Institution:** Bahria University, Islamabad (H-11 Campus) — Department of Computer Science  
**Course:** CSL 327 Computer Architecture Lab (Fall 2026)  
**Simulation Toolchain:** CPU Sim 4.0.11 (`CAproject_2.cpu`)  

## Group Members

| Name | Enrollment Number |
| :--- | :--- |
| **Syed Ahmed Hassan** | `09-134242-045` |
| **Zakariya Shoaib** | `09-134242-035` |

---

## Project Overview

This repository contains the complete Register Transfer Level (RTL) processor specification, assembly test suite, and project documentation for our **16-Bit Register-File Processor** developed in **CPU Sim 4.0.11**.

Unlike minimal accumulator-only architectures, this processor features:
* **16-Bit Data Word & Big-Endian Indexing:** Configured with `indexFromRight="false"` (`Bit 0 = MSB`, `Bit 15 = LSB`), supporting signed two's-complement arithmetic (`-32768` to `+32767`).
* **Unified 12-Bit Address Space:** `4,096 × 16-bit` words (`8 KB`) of `MainMemory` storing instructions upward from `0x000` and a downward-growing hardware stack initialized at `SP = 0xFFF` (`4095`).
* **4 General-Purpose Registers (`R[0..3]`):** Indexed dynamically via `rd` (`IR[4..5]`) and `rs` (`IR[6..7]`), supported by a 16-bit scratch accumulator (`ALU_TMP`) and dedicated `STATUS` halt bit (`STATUS[0]`).
* **Complete 16-Opcode Orthogonal ISA (`0x0`–`0xF`):** Covers signed 8-bit immediate loading (`MOVI`), register-indirect memory access (`LOAD`, `STORE`), ALU arithmetic and bitwise operations (`ADD`, `SUB`, `AND`, `NOT`), hardware stack operations (`PUSH`, `POP`), conditional/unconditional branching (`JMP`, `JZ`, `JN`), nested subroutines (`CALL`, `RET`), and 4-mode Console I/O (`IN`, `OUT`, `INCH`, `OUTCH`).

---

## Repository Structure

```text
.
├── CAproject_2.cpu               # CPU Sim 4.0.11 machine architecture & microinstructions
├── io_demo1_add.a                # Interactive console integer addition (17 + 25 = 42)
├── io_demo2_recursive_sum.a      # Recursive triangular summation using CALL/RET & PUSH/POP
├── io_demo3_hello_echo.a         # ASCII character output ("Hi!\n") and character echo
├── io_demo4_sum_until_zero.a     # Sentinel-controlled summation loop using JZ
├── tb1.a                         # Testbench 1: SignExt8, ADD, SUB, NOT, AND, JZ, JN
├── tb2.a                         # Testbench 2: Register-indirect array traversal (LOAD/STORE)
├── CSL327_Project_Report.pdf     # Complete CCP Technical Report
├── CSL327_Presentation.pptx      # Project Defense & Live Demo Presentation
└── README.md                     # Repository documentation and execution instructions
```

---

## Instruction Set Architecture (ISA) Summary

| Opcode | Mnemonic | Syntax | Bit Layout (`Bit 0 = MSB .. Bit 15 = LSB`) | Operation |
| :--- | :--- | :--- | :--- | :--- |
| `0x0` | `HALT` | `HALT` | `op[0..3] unused12[4..15]` | `STATUS[0] <- 1` (stop execution) |
| `0x1` | `MOVI` | `MOVI rd imm8` | `op[0..3] rd[4..5] un2[6..7] imm8[8..15]` | `R[rd] <- SignExtend16(imm8)` |
| `0x2` | `LOAD` | `LOAD rd rs` | `op[0..3] rd[4..5] rs[6..7] unused8[8..15]` | `R[rd] <- MainMemory[R[rs][4..15]]` |
| `0x3` | `STORE` | `STORE rd rs` | `op[0..3] rd[4..5] rs[6..7] unused8[8..15]` | `MainMemory[R[rd][4..15]] <- R[rs]` |
| `0x4` | `ADD` | `ADD rd rs` | `op[0..3] rd[4..5] rs[6..7] unused8[8..15]` | `ALU_TMP <- R[rd] + R[rs]; R[rd] <- ALU_TMP` |
| `0x5` | `SUB` | `SUB rd rs` | `op[0..3] rd[4..5] rs[6..7] unused8[8..15]` | `ALU_TMP <- R[rd] - R[rs]; R[rd] <- ALU_TMP` |
| `0x6` | `AND` | `AND rd rs` | `op[0..3] rd[4..5] rs[6..7] unused8[8..15]` | `ALU_TMP <- R[rd] & R[rs]; R[rd] <- ALU_TMP` |
| `0x7` | `NOT` | `NOT rd` | `op[0..3] rd[4..5] unused10[6..15]` | `ALU_TMP <- ~R[rd]; R[rd] <- ALU_TMP` |
| `0x8` | `PUSH` | `PUSH rd` | `op[0..3] rd[4..5] unused10[6..15]` | `SP <- SP - 1; MainMemory[SP] <- R[rd]` |
| `0x9` | `POP` | `POP rd` | `op[0..3] rd[4..5] unused10[6..15]` | `R[rd] <- MainMemory[SP]; SP <- SP + 1` |
| `0xA` | `JMP` | `JMP addr12` | `op[0..3] addr12[4..15]` | `PC <- addr12` |
| `0xB` | `JZ` | `JZ addr12` | `op[0..3] addr12[4..15]` | If `ALU_TMP == 0` then `PC <- addr12` |
| `0xC` | `JN` | `JN addr12` | `op[0..3] addr12[4..15]` | If `ALU_TMP[0] == 1` then `PC <- addr12` |
| `0xD` | `CALL` | `CALL addr12` | `op[0..3] addr12[4..15]` | `SP <- SP - 1; MainMemory[SP] <- PC; PC <- addr12` |
| `0xE` | `RET` | `RET` | `op[0..3] unused12[4..15]` | `PC <- MainMemory[SP]; SP <- SP + 1` |
| `0xF` | `IO` | `IO rd mode` | `op[0..3] rd[4..5] mode[6..7] unused8[8..15]` | Console I/O (`IN=0`, `OUT=1`, `INCH=2`, `OUTCH=3`) |

---

## How to Run in CPU Sim 4.0.11

1. Launch **CPU Sim 4.0.11** (requires Java Runtime Environment).
2. Open the machine definition file via **File → Open Machine...** and select `CAproject_2.cpu`.
3. Open any assembly program (e.g., `io_demo2_recursive_sum.a` or `tb2.a`) via **File → Open Text...**.
4. Assemble and load the program into `MainMemory` by pressing **Execute → Assemble, Load & Run** (or `Ctrl+G` / `Cmd+G`).
5. For interactive I/O programs (`io_demo1_add.a`, `io_demo2_recursive_sum.a`, `io_demo3_hello_echo.a`, `io_demo4_sum_until_zero.a`), enter valid 16-bit signed integers (`-32768` to `+32767`) or ASCII characters into the CPU Sim console prompt when requested.
6. Inspect final register values (`PC`, `SP`, `R[0..3]`, `ALU_TMP`, `STATUS`) and `MainMemory` cells directly in the simulator's hardware register and RAM panels.
