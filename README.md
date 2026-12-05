# alu-8bit-verilog
# 8-bit ALU in Verilog

## Description
8-bit Arithmetic Logic Unit supporting ADD, SUB, AND, OR, XOR, NOT, shift left and shift right, with carry, zero, negative and overflow flags.

## Tools Used
Verilog HDL, Xilinx Vivado 2024.1

## Operations
| op  | Operation |
|-----|-----------|
| 000 | ADD |
| 001 | SUB |
| 010 | AND |
| 011 | OR |
| 100 | XOR |
| 101 | NOT |
| 110 | Shift Left |
| 111 | Shift Right |

## Folder Structure
- `src/` design file
- `tb/` self-checking testbench

## How to Simulate
1. Create a new Vivado project and add the `src` and `tb` files.
2. Set the testbench as the top module and run behavioral simulation.

## Simulation Result
![Waveform](waveform.png)
