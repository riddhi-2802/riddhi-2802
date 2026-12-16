<img src="assets/header.svg" width="100%" alt="RIDDHIMA, sent one letter at a time as UART frames and decoded to ASCII bytes">

# Riddhima Prakash

I design digital hardware and take it from Verilog to layout. I'm studying Electronics and Communication Engineering at BMS College of Engineering, Bengaluru, and I'm looking for fresher roles in ASIC, SoC and FPGA design: RTL, verification and physical design.

**[LinkedIn](https://www.linkedin.com/in/riddhima-prakash-79b1362a6/)** | **[Email](mailto:riddhima2802@gmail.com)**

**Jump to:** [MAC array](#a-mac-array-that-skips-zeros) | [NeuroCore](#neurocore-a-risc-v-cpu-with-a-matrix-accelerator) | [UART to memory](#uart-to-memory-through-a-dma) | [Adders](#two-adders-from-rtl-to-gds) | [Major project](#major-project) | [Tools](#tools)

## A MAC array that skips zeros

<a href="https://github.com/riddhi-2802/sparsity-skipping-mac-array"><img src="assets/mac-array.svg" width="100%" alt="A 4x4 MAC array. As more inputs become zero, processing elements stop doing MACs. The same elements are highlighted on the real placed layout."></a>

Neural networks are full of zeros, and multiplying by zero is wasted work. Each of the 16 processing elements checks its weight and activation, and skips the MAC if either one is zero. I took the array through the full Sky130 flow to GDSII. The picture on the right is drawn from that final layout.

| MACs skipped at 75% zeros | Datapath delay | Clock target | Die area | Power | DRC / LVS |
|:--:|:--:|:--:|:--:|:--:|:--:|
| 12 of 16 | 6.94 ns | 10 ns | 0.554 mm² | 29.8 mW | 0 / 0 |

<details>
<summary><b>What I would fix next</b></summary>

<br>

- **Reset timing.** Worst slack is -1.25 ns. I traced it to the asynchronous reset recovery path, not the MAC datapath.
- **Antenna violations.** 122 pins and 116 nets are still flagged.

</details>

<details>
<summary><b>Run the sparsity test yourself</b></summary>

<br>

```bash
git clone https://github.com/riddhi-2802/sparsity-skipping-mac-array
cd sparsity-skipping-mac-array
iverilog -g2012 -o sim.out rtl/*.v tb/tb_sparsity_analysis.v && vvp sim.out
```

| Zeros | MACs run | MACs skipped |
|:--:|:--:|:--:|
| 0% | 16 | 0 |
| 25% | 12 | 4 |
| 50% | 8 | 8 |
| 75% | 4 | 12 |
| 100% | 0 | 16 |

</details>

**[Open the repository](https://github.com/riddhi-2802/sparsity-skipping-mac-array)**

## NeuroCore, a RISC-V CPU with a matrix accelerator

<img src="assets/neurocore.svg" width="100%" alt="One matrix job takes 706 cycles in dense mode and 440 cycles in 2:4 sparse mode, 1.6 times faster">

A 5-stage RISC-V pipeline (RV32I subset) that drives an 8x8 matrix accelerator through custom instructions, with a DMA engine to move the data. The same hardware handles dense and 2:4 sparse matrices. I built it in a team of two with Sandesh R Gowda.

<details>
<summary><b>How we verified it</b></summary>

<br>

- Directed and randomized testbenches, checked against a Python golden model.
- All 54 regression checks behaved as expected, including a 50-seed random sweep.
- We resolved 13 hazards between the CPU and the accelerator with stalls, forwarding and memory guards.
- Synthesis on Nangate45 estimates a 217 MHz clock, before layout.

</details>

<!-- When you have the link, add it here:
**[Open the repository](NEUROCORE-REPO-LINK)**
-->

## UART to memory, through a DMA

<a href="https://github.com/riddhi-2802/uart-axi-dma-controller"><img src="assets/uart-dma.svg" width="100%" alt="Bytes A5, 3C and 7F arrive over UART, queue in a FIFO, and are written to memory by a DMA controller"></a>

Serial bytes come in, wait in a FIFO, and a DMA controller writes them to consecutive memory addresses. It is written in SystemVerilog, with a testbench for each main block and one for the whole path. The memory side uses a simplified AXI-style write interface. Full AXI4-Lite handshaking is next.

<details>
<summary><b>Why the DMA has a WAIT_FIFO state</b></summary>

<br>

The FIFO output updates on the clock edge after a read is requested. If the DMA captured data straight away, it would write the previous byte. `WAIT_FIFO` gives the output one cycle to settle.

```mermaid
stateDiagram-v2
    direction LR
    [*] --> IDLE
    IDLE --> READ_FIFO: start
    READ_FIFO --> WAIT_FIFO
    WAIT_FIFO --> WRITE_AXI
    WRITE_AXI --> READ_FIFO: more bytes
    WRITE_AXI --> IDLE: done
```

</details>

<details>
<summary><b>See the end-to-end test result</b></summary>

<br>

```text
TEST 1: THREE BYTE TRANSFER
Sent: A5  3C  7F
Memory[0] = a5
Memory[1] = 3c
Memory[2] = 7f
TEST 1 PASSED

TEST 2: SINGLE BYTE TRANSFER
Sent: B2
Memory[0] = b2
TEST 2 PASSED
```

</details>

**[Open the repository](https://github.com/riddhi-2802/uart-axi-dma-controller)**

## Two adders, from RTL to GDS

My first full ASIC flow: a 4-bit ripple carry adder and a 4-bit carry lookahead adder, built in Verilog and taken through OpenLane on Sky130 to compare speed against area. Getting both to route meant debugging the power grid and the die and core sizes.

<details>
<summary><b>Watch how the carry moves in each one</b></summary>

<br>

<img src="assets/adders.svg" width="100%" alt="1111 + 0001: the carry ripples through four full adders, while the lookahead adder computes every carry at once">

</details>

**[Open the repository](https://github.com/riddhi-2802/ASIC-RTL-to-GDS-RCA-CLA)**

## Major project

**Acoustic sound localization on FPGA.** An FPGA system on a PYNQ-Z2 board that finds the direction a sound comes from, built in a team of four. I loaded the bitstreams and ran simulations.

**Learning now:** memory bottlenecks in GPUs, TPUs and other accelerators, and how designers get around them.

## Tools

| Area | What I use |
|:--|:--|
| **Languages** | Verilog, SystemVerilog, C, C++, ARM Assembly |
| **Simulation** | Icarus Verilog, GTKWave |
| **Synthesis and layout** | Yosys, OpenLane, OpenROAD, OpenSTA, Magic, KLayout, Cadence Virtuoso |
| **FPGA and embedded** | Xilinx Vivado, PYNQ-Z2 (Zynq-7000), Keil uVision |
| **Protocols** | AXI4-Lite, UART, I2S |
| **Process kits** | Sky130, Nangate45 |

## Outside the lab

I led Paramvah, my college's Eastern dance team, to more than 25 inter-college wins, and taught government school students through Rotaract's iTeach programme.

## My year in commits

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/riddhi-2802/riddhi-2802/output/snake-dark.svg">
  <img src="https://raw.githubusercontent.com/riddhi-2802/riddhi-2802/output/snake-light.svg" width="100%" alt="A snake eating the squares of my GitHub contribution graph">
</picture>
