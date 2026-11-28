# Five-Stage Pipelined MIPS32 Processor in Verilog

A simulation model of a 32-bit RISC processor with a five-stage pipeline and a custom MIPS-style instruction set. Three machine-code programs exercise register arithmetic, load/store operations, and a factorial loop. The factorial example shows the full datapath at work: it reads `7` from memory, repeatedly multiplies and branches, and stores `5040` at word address `198`.

The processor implements the 14 opcodes defined in [MIPS32.v](MIPS32.v). Programs use the project's six-bit opcode encoding and word-addressed memory. Standard RISC-V and MIPS32 binaries use different encodings.

## Run the factorial example

With Icarus Verilog and GTKWave on your PATH, run these commands from the repository root:

```powershell
iverilog -g2012 -s MIPS32_test3 -o factorial.vvp MIPS32.v MIPS32_TEST3.v
vvp factorial.vvp
gtkwave mips3.vcd
```

The testbench prints the running product in `R2`. The expected final memory values are `Mem[200] = 7` and `Mem[198] = 5040`. To inspect the existing simulation directly, open the committed [factorial waveform](mips3.vcd) in GTKWave.

## Pipeline architecture

The core has 32 registers of 32 bits each and a shared memory of 1,024 32-bit words for instructions and data. Register zero reads as zero. Two non-overlapping clock phases advance the pipeline registers.

| Stage | Rising edge | Operation |
| --- | --- | --- |
| Instruction fetch (IF) | `clk1` | Fetch an instruction from memory. On a taken branch, fetch directly from the target. |
| Instruction decode (ID) | `clk2` | Decode the opcode, read the source registers, and sign-extend the 16-bit immediate. |
| Execute (EX) | `clk1` | Perform the ALU operation, calculate a memory address, or evaluate a branch condition and target. |
| Memory access (MEM) | `clk2` | Read a word for a load or write the source operand for a store. |
| Writeback (WB) | `clk1` | Write an ALU result or loaded word to the destination register. A `HLT` instruction sets `HALTED`. |

### Supported instructions

| Class | Instructions |
| --- | --- |
| Register arithmetic and logic | `ADD`, `SUB`, `AND`, `OR`, `SLT`, `MUL` |
| Immediate arithmetic and comparison | `ADDI`, `SUBI`, `SLTI` |
| Memory access | `LW`, `SW` |
| Conditional branch | `BEQZ`, `BNEQZ` |
| Processor control | `HLT` |

Sequential fetch advances the PC by one word. Branch offsets are relative to the next sequential word address. In the factorial program, `BNEQZ` at address `8` uses offset `-4` to return to the multiply at address `5`: `(8 + 1) - 4 = 5`.

## Test programs

| Testbench | Program | Expected result | Waveform |
| --- | --- | --- | --- |
| [MIPS32_TEST1.v](MIPS32_TEST1.v) | Load 10, 20, and 25 into registers. Compute two dependent sums. | `R4 = 30`, `R5 = 55` | [mips.vcd](mips.vcd) |
| [MIPS32_TEST2.v](MIPS32_TEST2.v) | Load 85, add 45, and store the result in the next word. | `Mem[120] = 85`, `Mem[121] = 130` | [mips1.vcd](mips1.vcd) |
| [MIPS32_TEST3.v](MIPS32_TEST3.v) | Multiply the accumulator by a descending counter until it reaches zero. | `R2 = 5040`, `Mem[198] = 5040` | [mips3.vcd](mips3.vcd) |

To run either of the first two programs, change both the top module and testbench filename in the compile command (for example, `-s MIPS32_test2` and `MIPS32_TEST2.v`). Each testbench prints values for inspection and generates its own VCD file.

**What to look for in GTKWave:** In the factorial trace, expand `MIPS32_test3.mips2` and display `EX_MEM_ALUOut` and `EX_MEM_B` in decimal. At simulation time 815, the rising edge of `clk2` sees store address `198`, write data `5040`, and `TAKEN_BRANCH = 0`. Later, at time 847, `HALTED` rises. This shows the final store completing before the processor halts.

## Modeling notes

- **Data dependencies.** The test programs use dummy `OR` instructions to leave time for earlier results to reach the register file. The pipeline has no automatic stalls or operand forwarding.
- **Branch handling.** The fetch and execute blocks both schedule updates to `TAKEN_BRANCH` on the same `clk1` edge. On a taken branch, the updates can conflict, making suppression of a wrong-path write simulator-order dependent.
- **Simulation scope.** The testbenches initialize internal registers and memory directly. The design uses explicit `#2` delays to model pipeline updates in simulation.
