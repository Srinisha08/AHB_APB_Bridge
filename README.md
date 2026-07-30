# AHB-to-APB Bridge Design

A complete Verilog HDL implementation of an **AHB (Advanced High-performance Bus) to APB (Advanced Peripheral Bus) Bridge**. This project demonstrates the design, implementation, and functional verification of a bridge that converts AHB transactions into APB transactions, enabling communication between high-speed system buses and low-speed peripheral buses.

The design is implemented in **Verilog HDL** and functionally verified using **Xilinx ISE Design Suite** and **ISim Simulator**.

---

## Table of Contents

- Overview
- AMBA Bus Architecture
- Project Objective
- Repository Structure
- Design Modules
- Software Tools
- Simulation Results
- Applications
- Future Enhancements
- Author

---

# Overview

The AHB-to-APB Bridge acts as an interface between the Advanced High-performance Bus (AHB) and the Advanced Peripheral Bus (APB). Since AHB is designed for high-speed communication while APB is optimized for low-power peripheral devices, the bridge converts AHB transactions into APB transactions while maintaining protocol compatibility.

The bridge performs:

- Address latching
- Address decoding
- APB peripheral selection
- Read and write data transfer
- APB timing generation
- Protocol conversion between AHB and APB

---

# AMBA Bus Architecture

The **Advanced Microcontroller Bus Architecture (AMBA)**, developed by ARM, is an on-chip communication standard used in embedded systems and System-on-Chip (SoC) designs.

The AMBA specification defines three major buses:

### Advanced High-performance Bus (AHB)

AHB is designed for communication between processors, memories, DMA controllers, and other high-performance components. It supports pipelined and burst transfers to achieve high bandwidth.

### Advanced System Bus (ASB)

ASB is an alternative high-performance system bus used where the advanced features of AHB are not required.

### Advanced Peripheral Bus (APB)

APB is intended for low-bandwidth peripherals such as UARTs, Timers, GPIOs, and SPI controllers. It provides a simple, low-power interface using a two-cycle transfer protocol.

---

# Project Objective

The objective of this project is to design and verify a synthesizable **AHB-to-APB Bridge** capable of performing protocol conversion between the two buses.

The bridge performs the following functions:

- Accepts AHB read and write requests
- Latches the AHB address
- Decodes peripheral addresses
- Generates APB peripheral select (PSEL)
- Generates APB enable signal (PENABLE)
- Transfers write data from AHB to APB
- Returns read data from APB to AHB
- Supports single read and single write operations

---

# Repository Structure

```
AHB_APB_Bridge/
│
├── AHB_Master.v
├── AHB_slave.v
├── APB_FSM_Controller.v
├── APB_Interface.v
├── Bridge_Top.v
├── Bridge_tb.v
├── README.md
│
└── images/
    ├── Block_Diagram.png
    ├── Bridge_Top_Schematic.png
    └── Simulation_Waveform.png
```

---

# Design Modules

## AHB_Master

Generates AHB read and write transactions used to verify the bridge functionality during simulation.

## AHB_slave

Receives AHB bus transactions and forwards the required control information to the bridge.

## APB_FSM_Controller

Implements the finite state machine responsible for controlling APB timing and generating control signals including **PSEL**, **PENABLE**, and **PWRITE**.

## APB_Interface

Interfaces with the APB peripheral by generating APB address, control, and data signals.

## Bridge_Top

Top-level module integrating all submodules to implement the complete AHB-to-APB Bridge.

## Bridge_tb

Behavioral testbench used to verify the bridge through read and write operations.

---

# Software Tools

| Tool | Description |
|------|-------------|
| HDL | Verilog HDL |
| Design Tool | Xilinx ISE Design Suite 14.x |
| Simulator | ISim |

---

# Simulation Results

The bridge was successfully verified through functional simulation.

### ✔ Single Write Operation

- AHB issues a write request.
- Bridge latches the address.
- APB generates **PSEL**, **PENABLE**, and **PWRITE**.
- Write data is successfully transferred from AHB to APB.

### ✔ Single Read Operation

- AHB issues a read request.
- Bridge converts the transaction into an APB read.
- APB returns the requested data.
- Read data is correctly transferred back to the AHB bus.

### Functional Verification

The simulation confirms:

- Successful AHB-to-APB protocol conversion
- Correct address decoding
- Proper APB control signal generation
- Successful write transaction
- Successful read transaction
- Correct data transfer between AHB and APB buses

---


## Block Diagram
<img width="828" height="355" alt="image" src="https://github.com/user-attachments/assets/306a4427-e0bf-41f5-815b-4ab1c5505ecb" />

The AMBA (Advanced Microcontroller Bus Architecture) defines a standardized on-chip communication framework developed by ARM. In this architecture, the AHB bus is used for high-speed communication between processors and memory, while the APB bus connects low-power peripherals. The AHB-to-APB Bridge acts as an interface between these buses, translating AHB transactions into APB transactions for efficient communication.
## Bridge Top Schematic

<img width="532" height="647" alt="WhatsApp Image 2026-07-30 at 17 55 27" src="https://github.com/user-attachments/assets/51899fbd-7b3b-49d5-b953-c7581fdbd6e2" />

The Bridge_Top module integrates the AHB Slave Interface, APB FSM Controller, and APB Interface into a complete AHB-to-APB bridge. The AHB Slave Interface receives AHB transactions, the APB FSM Controller generates the required APB control signals, and the APB Interface performs address, control, and data transfers to the APB peripheral. During simulation, the Bridge_Top module is driven by the AHB Master through the testbench.
## Simulation Waveform

<img width="1413" height="603" alt="image" src="https://github.com/user-attachments/assets/15f75080-2035-424d-8730-bd5166815e4b" />

The functional simulation verifies the correct operation of the AHB-to-APB bridge. A single write transaction transfers data from the AHB bus to the APB bus, while a single read transaction retrieves data from the APB bus and returns it to the AHB bus. The waveform confirms proper generation of APB control signals (PSEL, PENABLE, and PWRITE), successful address decoding, and accurate data transfer between the two bus protocols.

# Applications

- ARM-based Embedded Systems
- FPGA Designs
- System-on-Chip (SoC)
- Peripheral Bus Interfaces
- Digital System Design
- AMBA-Based Architectures

---

# Future Enhancements

- Burst transfer support
- Multiple APB peripheral selection
- Error response handling
- Wait-state support
- Performance optimization
- Low-power bus interface implementation

---

# Author

**Darani Srinisha**

**M.Tech**

