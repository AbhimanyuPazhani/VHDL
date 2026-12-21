# VHDL Projects Repository

## Overview
This repository contains a collection of VHDL projects developed during my internship at NSIC Technical Service Centre, Chennai (Ekkatuthangal branch) from May 2024 to June 2024.

The work focuses on fundamental digital design concepts implemented using VHDL, along with simulation, synthesis, and verification using ModelSim and Altera tools.

Each project has its own folder with the VHDL source and its ModelSim screenshots.

---

## Internship Details
- Organization: NSIC Technical Service Centre  
- Location: Chennai, India  
- Duration: May 2024 – June 2024  
- Recognition: Awarded Best Performer of the batch  

---

## Tools and Technologies
- VHDL  
- ModelSim (Simulation and Verification)  
- Altera (Intel FPGA tools)  
- Digital Design and RTL Development  

---

## Project List

| Project | Source | Description | Simulation |
|---|---|---|---|
| AND Logic Gate | [andgate.vhd](01_and_gate/andgate.vhd) | Basic combinational logic | [view](01_and_gate/simulation.png) |
| D Latch | [dlat.vhd](02_d_latch/dlat.vhd) | Level-sensitive storage element with clear | [view](02_d_latch/simulation.png) |
| 3-Bit Counter | [counter.vhd](03_3bit_counter/counter.vhd) | Falling-edge up counter with asynchronous clear | [view](03_3bit_counter/simulation.png) |
| 4:1 Multiplexer | [mux_1.vhd](04_multiplexer/mux_1.vhd) | Combinational data selection | [view](04_multiplexer/simulation.png) |
| Dynamic Multiplexer | [dyna_mux.vhd](05_dynamic_multiplexer/dyna_mux.vhd) | Clocked 4:1 multiplexer with clear | [view](05_dynamic_multiplexer/simulation.png) |
| Multiplexer with Counter | [cntmux.vhd](06_multiplexer_counter/cntmux.vhd) | A 3-bit counter drives the select lines of an 8:1 multiplexer | [view](06_multiplexer_counter/simulation.png) |
| 3-to-8 Decoder | [threebit.vhd](07_3to8_decoder/threebit.vhd) | 3 inputs, 8 outputs | [view](07_3to8_decoder/simulation.png) |
| Digitally Controlled Oscillator | [dco.vhd](08_dco/dco.vhd) | A 4-bit counter selects one of 16 input values | [view](08_dco/simulation.png) |

The 4:1 multiplexer also has a [dataflow view](04_multiplexer/dataflow.png).

---

## Key Learnings
- RTL design using VHDL  
- Combinational and sequential circuit implementation  
- Simulation and debugging using ModelSim  
- Basic FPGA design flow (design → simulate → synthesize → validate)  

---

## Usage
You can explore the code, simulate the designs using ModelSim, and modify them for your own learning or projects.

---

## Author
Abhimanyu P  
Tamil Nadu, India  

---

## Note
This repository is part of my internship work and is intended to demonstrate foundational digital design and VHDL programming skills.
