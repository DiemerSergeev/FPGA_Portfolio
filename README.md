# FPGA & Digital Design Portfolio

Digital design projects done during the M.Sc. in Micro- and Nanoelectronics at Peter the Great St. Petersburg Polytechnic University (SPbPU), 2024-2025, and in the YADRO Digital Synthesis School. The work covers RTL design in Verilog and SystemVerilog, finite state machines, sensor and video interfaces, testbench-based verification, FPGA implementation in Vivado and Xilinx ISE, and a RISC-V core simulation.

**Languages and tools:** Verilog, SystemVerilog, Vivado (xsim, ILA, Tcl batch build), Xilinx ISE, Verilator, Icarus Verilog, RISC-V assembly and C.
**Boards:** Digilent Arty A7-35T (Artix-7), Xilinx Spartan-6.

## Projects

| # | Project | What it shows | Repository |
|---|---------|---------------|------------|
| 1 | FPGA Sensor System (team project) | HC-SR04 and DHT11 drivers, sensor polling interface, VGA text output at 640x480 60 Hz, ILA debugging, Vivado Tcl build | [Project_FPGA](https://github.com/DiemerSergeev/Project_FPGA) |
| 2 | Moore FSM and 7-segment display controller | Decoder written in two styles, clock divider and counter, Moore FSM with an error state, testbenches, UCF pin constraints | [verilog-7seg-moore-fsm](https://github.com/DiemerSergeev/verilog-7seg-moore-fsm) |
| 3 | SCR1 RISC-V core customization | Reset and trap vector changes, breakpoint handler, linker script, simulation with Verilator | [scr1 (lab_scr1_sim branch)](https://github.com/DiemerSergeev/scr1/tree/lab_scr1_sim) |
| 4 | YADRO Digital Synthesis School assignments | SystemVerilog modules with testbenches: bit-serial arithmetic, handshake converters, arbiter, saturating arithmetic, floating-point sorter | [YADRO_FPGA](https://github.com/DiemerSergeev/YADRO_FPGA) |

## 1. FPGA Sensor System (team project)

A device that measures distance with an HC-SR04 ultrasonic sensor and temperature and humidity with a DHT11 sensor, and shows the readings on a VGA monitor. A button switches between the two screens. Status LEDs show sensor activity, and an integrated logic analyzer (ILA) is used for hardware debugging.

- **Stack:** SystemVerilog, Vivado (synthesis, implementation, bitstream generation driven by a Tcl script), Arty A7-35T, 100 MHz clock.
- **Modules:** HC-SR04 driver, DHT11 driver, sensor interface with periodic polling, VGA timing and text rendering, pulse stretcher for the LEDs, top module.
- **Own contribution:** the HC-SR04 driver (FSM with a 10 us trigger, echo-width measurement, distance conversion, start/done interface) with a testbench, plus debugging of the top-level and sensor interface modules.

## 2. Moore FSM and 7-Segment Display Controller

University lab work (2024) in Verilog for a Spartan-6 board, built with Xilinx ISE.

- 7-segment decoder for values 0 to F, written with `case` and with `if/else`.
- 4-bit counter driven by a divided clock.
- Moore FSM with three working states and an error state shown on the display.
- A testbench for each module and `.ucf` constraint files for the board pins.

## 3. SCR1 RISC-V Core Customization

Lab work on the open-source SCR1 core, simulated in Verilator.

- A RISC-V assembly and C algorithm verified with a program dump and the Venus simulator.
- Reset and trap vectors moved to custom addresses (0x1400 and 0xB40).
- A breakpoint handler that prints a message, with a matching linker script, checked on the `sbreak` test.

## 4. YADRO Digital Synthesis School Assignments

Course in progress (self-paced). 26 completed SystemVerilog modules with testbenches, including:

- bit-serial arithmetic
- valid/busy handshake converters
- round-robin arbiter
- saturating signed arithmetic
- floating-point sorter with error propagation

## Contact

Dmitrii Sergeev - HCMC, Vietnam - dmitrii.sergeev.alekseevich@gmail.com
