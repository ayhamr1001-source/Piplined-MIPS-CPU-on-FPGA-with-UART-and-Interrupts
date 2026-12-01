<div align="center">

# 🧠 Pipelined MIPS CPU on FPGA
### with UART and Interrupts

**A MIPS-based microcontroller (MCU) designed in VHDL and deployed on an Altera / Intel DE10-Standard FPGA board**

![VHDL](https://img.shields.io/badge/Language-VHDL-5B2C83?style=for-the-badge)
![FPGA](https://img.shields.io/badge/Target-Altera%20DE10--Standard-0071C5?style=for-the-badge)
![ISA](https://img.shields.io/badge/ISA-MIPS%2032--bit-C0392B?style=for-the-badge)
![Clock](https://img.shields.io/badge/Clock-50%20MHz-27AE60?style=for-the-badge)

</div>

---

## 📑 Table of Contents

1. [Project Aim](#-project-aim)
2. [Architecture Overview](#-architecture-overview)
3. [Memory Map and Memory-Mapped I/O](#-memory-map-and-memory-mapped-io)
4. [Hardware I/O](#-hardware-io-on-the-board)
5. [CPU Peripherals](#-cpu-peripherals)
6. [Interrupt System](#-interrupt-system)
7. [PC Communication (UART / RS-232)](#-pc-communication-uart--rs-232)
8. [Tools and Verification](#-tools-and-verification)
9. [Repository Contents](#-repository-contents)

---

## 🎯 Project Aim

Design, synthesize and analyze a **MIPS CPU core** with **memory-mapped I/O**, **interrupt capability** and a **serial (UART) peripheral**, then turn it into a complete **MCU** running on an FPGA.

| Goal | Description |
|---|---|
| ⚙️ **CPU core** | 32-bit MIPS ISA compatible core. The base design is single-cycle; this repository implements the **pipelined** version (bonus) |
| 🔌 **MCU concept** | Understand the difference between a bare CPU and an MCU (CPU + memory + peripherals) |
| 🧩 **FPGA memory** | Understand how FPGA on-chip memory is structured and used as instruction and data caches |
| 📡 **Serial link** | UART communication between the MCU and a PC (bonus) |

---

## 🏗️ Architecture Overview

The MCU follows a **Harvard architecture** (separate program and data memories) to increase throughput and simplify the logic. The CPU has a standard MIPS register file, instructions are 32 bits wide, and the whole system runs from a **single 50 MHz clock**.

<div align="center">

<img src="images/fig1_system_architecture.png" alt="MCU system architecture" width="850">

*Figure 1: MCU system architecture. The MIPS CPU (blue box) connects to the program and data caches. Peripherals sit on the data memory bus.*

</div>

### Key design rules

- ✅ Top level and MIPS core are **structural**
- ✅ **Single clock** (`CLK`, 50 MHz) for the entire design
- ✅ **KEY0** is a synchronous system **RESET** (brings the PC to the first program instruction)
- ✅ **SW9** is **PC ENA** (enables the program counter)
- ✅ Program memory (I-Cache) and data memory (D-Cache) both have **1-clock** read and write latency

### MIPS instruction formats

| Type | Bits 31 → 0 |
|:---:|---|
| **R** | `opcode (6)` · `rs (5)` · `rt (5)` · `rd (5)` · `shamt (5)` · `funct (6)` |
| **I** | `opcode (6)` · `rs (5)` · `rt (5)` · `immediate (16)` |
| **J** | `opcode (6)` · `address (26)` |

---

## 🗺️ Memory Map and Memory-Mapped I/O

The data address space is **4 kB**, 32-bit word aligned. Addresses `0x000`–`0x7FC` are data memory. Addresses from `0x800` upward are **Special Function Registers (SFRs)** spread across the I/O devices.

<div align="center">

<img src="images/fig2_address_space.png" alt="Data address space" width="520">

*Figure 2: Data address space containing data memory and memory-mapped I/O.*

</div>

### Register address table

| Address | Register | Size | Mode | Description |
|:---:|---|:---:|:---:|---|
| `0x800` | `PORT_LEDR` | byte | Out | Red LEDs (LEDR7–0) |
| `0x804` | `PORT_HEX0` | byte | Out | 7-segment HEX0 |
| `0x805` | `PORT_HEX1` | byte | Out | 7-segment HEX1 |
| `0x808` | `PORT_HEX2` | byte | Out | 7-segment HEX2 |
| `0x809` | `PORT_HEX3` | byte | Out | 7-segment HEX3 |
| `0x80C` | `PORT_HEX4` | byte | Out | 7-segment HEX4 |
| `0x80D` | `PORT_HEX5` | byte | Out | 7-segment HEX5 |
| `0x810` | `PORT_SW` | byte | In | Switches SW7–0 |
| `0x814` | `PORT_KEY` | nibble | In | Push-buttons KEY3–KEY1 |
| `0x818` | `UCTL` | byte | R/W | UART control and status |
| `0x819` | `RXBF` | byte | R | UART receive buffer |
| `0x81A` | `TXBF` | byte | R/W | UART transmit buffer |
| `0x81C` | `BTCTL` | byte | R/W | Basic Timer control |
| `0x820` | `BTCNT` | word | R/W | Basic Timer counter |
| `0x824` | `BTCCR0` | word | R/W | Timer compare register 0 |
| `0x828` | `BTCCR1` | word | R/W | Timer compare register 1 |
| `0x82C` | `IE` | byte | R/W | Interrupt Enable |
| `0x82D` | `IFG` | byte | R/W | Interrupt Flag |
| `0x82E` | `TYPE` | byte | R | Interrupt Type |

<div align="center">

<img src="images/memory_map_full.png" alt="Memory mapped I/O definitions" width="850">

*Figure 3: Memory-mapped I/O definitions. Red marks GPIO without interrupts, green marks peripherals with interrupt capability.*

</div>

---

## 🔌 Hardware I/O on the Board

The design runs on the **DE10-Standard** FPGA board.

| Direction | Resource |
|---|---|
| **Input** | 10 switches (SW9–SW0) and 4 debounced push-buttons (KEY3–KEY0) |
| **Output** | 10 red LEDs (LEDR9–LEDR0) and 6 seven-segment displays (HEX5–HEX0) |

<div align="center">

<img src="images/board_io.png" alt="DE10-Standard board I/O" width="700">

*Figure 4: Input and output resources on the DE10-Standard board.*

</div>

### GPIO peripheral

The GPIO is a simple address decoder with buffer registers (D-latches) mapped into the data address space. It lets the CPU drive the LEDs and 7-segment displays and read the switches.

<div align="center">

<img src="images/fig3_gpio.png" alt="GPIO memory-mapped connection" width="900">

*Figure 5: Primitive GPIO peripheral connection using the memory-mapped I/O approach.*

</div>

---

## 🧰 CPU Peripherals

### ⏱️ Basic Timer

A 32-bit counter (`BTCNT`) with a selectable clock divider (MCLK, /2, /4, /8), two compare registers (`BTCCR0`, `BTCCR1`), a PWM-style output unit and a programmable interrupt tap (`BTIPx`) that sets `BTIFG`.

<div align="center">

<img src="images/timer_block.png" alt="Basic Timer block diagram" width="520">

*Figure 6: Basic Timer block diagram.*

</div>

<div align="center">

<img src="images/timer_regs.png" alt="Basic Timer registers" width="700">

*Figure 7: Timer control, counter and compare registers.*

</div>

<div align="center">

<img src="images/timer_waveform.png" alt="Timer output waveform" width="560">

*Figure 8: Timer output mode (reset/set). The output toggles at the compare points `BTCL1` and `BTCL0`.*

</div>

### 📡 UART (bonus)

A degenerated USART running in **UART mode only**:

- 1 start bit, 1 stop bit, 8 data bits, no parity
- Independent transmit and receive shift registers
- Separate transmit and receive buffer registers
- LSB-first transmission and reception
- Programmable baud rate (**9600** or **115200**)
- Status flags for error detection (framing, parity, overrun, busy)
- Independent interrupts for receive (`RXIFG`) and transmit (`TXIFG`)

<div align="center">

<img src="images/uart_regs.png" alt="UART control register" width="680">

*Figure 9: UART control register (`UCTL`) bit fields.*

</div>

---

## ⚡ Interrupt System

A basic **interrupt controller** with three registers (`IE`, `IFG`, `TYPE`) connects the peripherals to the CPU through the `INTR` / `INTA` handshake.

<div align="center">

<img src="images/intc_block.png" alt="Interrupt controller" width="560">

*Figure 10: Interrupt controller connected to the CPU.*

</div>

### How an interrupt flag works

Each interrupt source sets a flag in a D flip-flop. The flag is ANDed with its enable bit. All the enabled flags are ORed together and ANDed with the global interrupt enable (`GIE`) to produce `INTR`.

<div align="center">

<img src="images/irq_single.png" alt="Single interrupt handling" width="400">
<img src="images/irq_multi.png" alt="Multiple interrupt sources" width="480">

*Figure 11: Handling an interrupt (left) and handling several interrupt sources (right).*

</div>

<div align="center">

<img src="images/ie_ifg_regs.png" alt="IE and IFG registers" width="620">

*Figure 12: Interrupt Enable (`IE`) and Interrupt Flag (`IFG`) registers.*

</div>

### Interrupt types and priority

| TYPE | Source | Flag | Priority |
|:---:|---|:---:|---|
| `00h` | RESET | NMI | Highest (non-maskable) |
| `04h` | UART status error | – | Maskable |
| `08h` | UART RX | `RXIFG` | Maskable |
| `0Ch` | UART TX | `TXIFG` | Maskable |
| `10h` | Basic Timer | `BTIFG` | Maskable |
| `14h` | KEY1 | `KEY1IFG` | Maskable |
| `18h` | KEY2 | `KEY2IFG` | Maskable |
| `1Ch` | KEY3 | `KEY3IFG` | Lowest |

### Flag clearing rules

- `BTIFG` clears automatically when the interrupt is serviced.
- `RXIFG` clears when serviced or when `RXBUF` is read.
- `TXIFG` clears when serviced or when a character is written to `TXBUF`.
- `KEYiIFG` is cleared manually by software.
- `GIE` is cleared in hardware when an interrupt is taken and set again on return.

### Interrupt service protocol (single-cycle CPU)

**Taking an interrupt** (2–3 cycle latency):

1. `GIE = 0` (bit `$k0[0] = 0`)
2. Write the `TYPE` register onto the data bus
3. Assert `INTA = 1`
4. Emulate a `load` of the TYPE content followed by a `jal` to `Mem[TYPE]`

**Returning** (1 cycle): `reti` (`jr $k1`) sets `GIE = 1` and jumps to the return address in `$k1`.

---

## 💻 PC Communication (UART / RS-232)

The MCU talks to a PC through a USB-to-serial adapter (FTDI driver emulating a standard RS-232 port). The PC side can be a terminal program (Tera Term, PuTTY, HyperTerminal) or a script. This repository includes `PC_side.py`.

<div align="center">

<img src="images/rs232.png" alt="MCU to PC communication" width="260">

*Figure 13: FPGA board connected to a PC terminal through a USB-to-serial adapter.*

</div>

### Demo menu (sent from the MCU to the PC)

```
Menu
1. Count up from 0x00 onto LEDG with delay ~0.5 sec
2. Count down from 0xFF onto LEDR with delay ~0.5 sec
3. Clear all LEDs
4. On each KEY1 press, send a message to the PC
5. Show Menu
```

---

## 🧪 Tools and Verification

| Tool | Purpose |
|---|---|
| **Quartus** | Synthesis, fitting, pin planning, timing analysis (critical path and max frequency) |
| **ModelSim** | Simulation with maximal coverage |
| **Signal Tap** | On-chip proof of work on the real FPGA |
| **MARS** | MIPS assembler and simulator, exports memory contents in a format VHDL can read |

---

## 📂 Repository Contents

| File | Description |
|---|---|
| `MCU.vhd` | MCU top-level integrating CPU, memory and peripherals |
| `QuartusTop.vhd` | Quartus top-level wrapper and pin connections |
| `GPIO.vhd` | LED, 7-segment and switch ports |
| `BidirPin.vhd` | Bidirectional pin helper |
| `BasicTImer.vhd` | Basic Timer peripheral |
| `InterruptController.vhd` | Interrupt controller (`IE`, `IFG`, `TYPE`) |
| `aux_package.vhd` | Shared VHDL package |
| `Program.hex` / `Data.hex` | Program and data memory initialization files |
| `Hex2Binary.vhd` / `Binary2Hex.vhd` | Hex and binary conversion helpers |
| `PC_side.py` | PC-side serial terminal script |
| `CPU EE Final Project.pdf` | Original assignment definition |

---

<div align="center">

*Built as an academic project in digital system design on FPGA.*

</div>
