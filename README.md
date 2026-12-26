# RTL Synthesis and Graphical Place-and-Route Analysis of a Full Adder

## Project Overview

This project explores the RTL design, functional verification, FPGA synthesis, and graphical place-and-route analysis of a 1-bit full adder.

Two implementations are developed and evaluated:

1. **Baseline implementation:** A conventional full-adder design using XOR, AND, and OR logic.
2. **NAND-based implementation:** A full-adder design constructed using nine NAND gates.

The objective is to understand how different RTL implementations are mapped into hardware and to examine their resource utilization and timing characteristics.

## Design and Verification

- Designed both full-adder implementations in Verilog HDL.
- Developed testbenches to verify the functionality.
- Tested all eight possible combinations of the three inputs.
- Examined the simulation results to confirm the expected Sum and Carry outputs.

## Synthesis and Implementation Flow

The project uses the following tools and workflow:

- **Icarus Verilog:** RTL simulation and functional verification.
- **Yosys:** RTL synthesis.
- **ABC:** Logic optimization and LUT mapping.
- **Graphviz:** Visualization of synthesized logic/netlists.
- **nextpnr-ice40:** FPGA placement, routing, and timing analysis.

The implementation flow targets the iCE40 FPGA architecture.

## Reported Results

The documented implementation analysis includes:

- Logic-cell utilization.
- Synthesized netlist visualizations.
- Placement and routing results.
- Routed timing paths and delay analysis.
- Maximum-frequency estimation.

The reported implementation results include 4 of 1,280 logic cells utilized, a worst-case delay of 6.75 ns, and an estimated maximum frequency of 148.24 MHz.

These are tool-reported FPGA implementation results, not measurements from a physical FPGA board.

## Project Documentation

The complete project documentation is available in the [`documentation`](documentation/) folder.

It includes the Verilog source code, testbenches, design decisions, tool commands, synthesis and implementation flow, visualizations, and analysis of the results.

**For the complete methodology and results, refer to:**

[Full Adder RTL Synthesis and Physical Design — Project Documentation (PDF)](documentation/Full_Adder_RTL_Synthesis_and_Physical_Design.pdf)

## Key Learning Outcomes

- RTL design and functional verification using Verilog.
- Understanding alternative gate-level implementations.
- RTL synthesis and technology mapping.
- Interpreting synthesized netlists.
- Understanding FPGA placement, routing, and timing analysis.
- Comparing implementation results using hardware resource and timing metrics.
