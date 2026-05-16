# RISC-V RV32I Single-Cycle CPU

A complete 32-bit RISC-V (RV32I) single-cycle processor implemented in SystemVerilog. This project explores the internal architecture of modern processors by translating the RISC-V instruction set into hardware logic capable of executing real programs.

---

# Overview

I implemented a modular RV32I-compatible CPU using a single-cycle architecture. The processor fetches, decodes, and executes instructions entirely in hardware using SystemVerilog RTL.

The design demonstrates the complete datapath and control flow of a processor, including instruction fetch, decode, register operations, ALU execution, branching, and memory access.

The goal of this project is to deeply understand:
- Computer architecture
- Instruction execution flow
- RTL hardware design
- Processor datapath/control integration
- Hardware-software interaction

---

# Key Features

## ISA Support
- RISC-V RV32I Base Integer ISA

## Architecture
- 32-bit Single-Cycle CPU
- Modular datapath design
- Centralized control logic

## Implemented Instruction Types
- R-type
- I-type
- S-type
- B-type
- U-type
- J-type

## Supported Operations
- Arithmetic operations
- Logical operations
- Branch instructions
- Load/store instructions
- Jump instructions
- Register write-back

---

# Hardware Modules

The processor is organized into modular RTL components:

## Fetch Unit
- Program Counter (PC)
- Instruction fetch logic

## Decode Unit
- Instruction field extraction
- Opcode decoding
- Control signal generation

## Register File
- 32 general-purpose registers
- Dual-read, single-write architecture

## ALU
- Arithmetic and logical execution
- Branch comparisons

## Branch Control
- Conditional branching
- Jump target generation

## Data Memory
- Byte-addressable memory
- Load/store operations

## Control Unit
- Instruction-type decoding
- Datapath control generation

## Top-Level Integration
- Complete processor interconnect

---

# Processor Workflow

For every instruction, the processor performs:

1. Fetch instruction from instruction memory
2. Decode instruction fields
3. Read source registers
4. Execute ALU operation
5. Access memory (if required)
6. Write result back to register file
7. Update Program Counter

Since this is a single-cycle architecture, all stages complete within one clock cycle.

---

# Technologies Used

- SystemVerilog
- ModelSim / QuestaSim
- RTL Design
- RISC-V ISA
- Digital Logic Design

---

# Project Structure

```text
RV32I/
├── rtl/        # Core CPU RTL modules
├── tb/         # Testbench files
├── mem/        # Machine code programs
├── sim/        # Simulation scripts
├── docs/       # Diagrams and waveforms
└── README.md
```

---

# Simulation

## Run Simulation

```bash
cd sim
vsim -do run.do
```

---

# What to Observe

- Program Counter updates
- Instruction fetch flow
- Register reads/writes
- ALU computations
- Branch execution
- Memory transactions
- Control signal activity

---

# Programs Executed

## Fibonacci Sequence Generator
The processor successfully executes a RISC-V Fibonacci program using:
- RISC-V assembly
- Machine code instructions
- Iterative looping
- Register-based computation
- Memory write-back

---

# Verification

The design was verified using:
- Functional simulation
- Instruction-level validation
- Register monitoring
- Memory inspection
- Waveform analysis

---

# Learning Outcomes

This project explores:
- Processor microarchitecture
- Instruction set implementation
- RTL datapath design
- Hardware control logic
- Computer organization
- Digital system integration
- ISA-to-hardware translation

---

# Future Improvements

- 5-stage pipelined architecture
- Hazard detection unit
- Data forwarding
- Branch prediction
- Cache integration
- Performance optimization
- AXI/APB bus support

---

# Author

Titiksha Kamana

---

# License

This project is intended for educational and research purposes.
