<div align="center">

| [![](https://img.shields.io/badge/🏠_Home-333?style=for-the-badge)](./README.md) | [![](https://img.shields.io/badge/Dil-Türkçe-red?style=for-the-badge&logo=turkey&logoColor=white)](./01-Fiziksel-Katman.md) |
| :---: | :---: |

</div>

---

# 🚛 Chapter 1: Physical Layer and TWAI Hardware

UART, I2C, or SPI are gentle protocols; they work on desktops and in clean environments.
**CAN Bus (Controller Area Network)** is a battlefield. It is designed to work flawlessly amidst electric motor noise, high magnetic fields, and meters of cable mess.

In this chapter, we will see how the ESP32 connects to this "Tank-like" protocol.

---

## 1.1 Naming Confusion: CAN or TWAI? 🤔

If you search for the word "CAN" in ESP32 documentation, you won't find it. Instead, it says **TWAI (Two-Wire Automotive Interface)**.
* **Reason:** The name "CAN" is a trademark of Bosch. Espressif changed the name to avoid paying license fees.
* **Reality:** The TWAI hardware is 100% compatible with **CAN 2.0B** standards. You can use it with peace of mind.

---

## 1.2 "Controller" vs. "Transceiver" Difference 🔌

The most common mistake in the CAN Bus world is trying to connect ESP32 pins directly to the bus line. This will not work (or will burn the chip). The system consists of two parts:

1.  **CAN Controller (The Brain):**
    * It is **inside** the ESP32 (TWAI Hardware).
    * It prepares data packets, counts errors, and manages priority (arbitration).
    * Output: **TX** and **RX** (TTL Level, 0V - 3.3V).

2.  **CAN Transceiver (The Muscle):**
    * It must be **outside** the ESP32 (e.g., `SN65HVD230` or `TJA1050`).
    * It converts the digital signal (TX/RX) coming from the ESP32 into **Differential Voltages** (CAN_H / CAN_L) on the cable.
    * It provides high voltage protection.

> **⚠️ Critical Warning (Voltage Level):**
> The most common chip on the market, **TJA1050**, runs on 5V. Be careful when using it with ESP32 (3.3V).
> The safest and most modern option for ESP32 is the **SN65HVD230** (3.3V) module.

---

## 1.3 Differential Voltages: "Seesaw Logic" ⚖️

CAN Bus uses differential signals like RS-485, but the logic is slightly different. The state of the line is determined by the voltage difference.

| Logical State | CAN Terminology | CAN High (V) | CAN Low (V) | Difference (Diff) | Meaning |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Logic 0** | **Dominant** | 3.5V | 1.5V | 2.0V | "I am here!" (Active) |
| **Logic 1** | **Recessive** | 2.5V | 2.5V | 0V | "Silence" (Passive) |

* **Why "Dominant"?** If one device pushes a "0" (Dominant) onto the line, even if another device tries to push a "1" (Recessive), the line physically becomes "0". This is the foundation of the **Collision Avoidance** system. 0 always crushes 1.

```mermaid
graph LR
    subgraph ESP32_NODE [ESP32 Node 1]
    CPU1[TWAI Controller] -- TX/RX --> TR1[SN65HVD230\nTransceiver]
    end

    subgraph DEVICE_NODE [Motor Driver Node 2]
    TR2[Transceiver] -- TX/RX --> CPU2[MCU]
    end

    TR1 -- CAN H (Green) --> BUS_H[Main Bus (+)]
    TR1 -- CAN L (Blue) --> BUS_L[Main Bus (-)]
    
    BUS_H --- TR2
    BUS_L --- TR2

    RES1[120Ω\nTermination] --- BUS_H
    RES1 --- BUS_L
    
    RES2[120Ω\nTermination] --- BUS_H
    RES2 --- BUS_L

    style BUS_H fill:#ffeb3b,stroke:#fbc02d,stroke-width:4px
    style BUS_L fill:#4fc3f7,stroke:#0288d1,stroke-width:4px
    style TR1 fill:#ffccbc,stroke:#d84315
    style RES1 fill:#e0e0e0,stroke:#616161
```

---

## 1.4 Termination Resistor 🛑

It is **mandatory** to install a **120 Ohm** resistor at the very beginning and very end of the CAN line.

* **Reason:** Signal Reflection. Electrical signals arriving at the end of the cable bounce back like sound hitting a wall (Echo). This echo corrupts the actual data. The 120 Ohm resistor absorbs this energy by converting it into heat (acts like a sponge).
* **Rule:** It must be only at the two ends of the line. No resistors on intermediate devices (Stubs)!

---

## 1.5 Wiring Rules 📏

1.  **Twisted Pair:** CAN_H and CAN_L wires must be twisted together. Magnetic noise affects both wires simultaneously, and the differential difference remains unchanged (Common Mode Rejection).
2.  **Stub Length:** "Stub" cables going from the main line to the device should be as short as possible (< 30cm). Long stubs cause signal degradation.
3.  **Grounding:** Although it is differential, there should not be a huge gap between the GND levels of the devices. Carrying a GND line is recommended for long distances.

---

## ✅ Summary: First Setup Checklist

1.  **Chip Selection:** Get the **SN65HVD230** module compatible with 3.3V for ESP32.
2.  **Pin Selection:** You can assign any two GPIOs on ESP32 as TX/RX (Matrix Switch). Defaults are usually GPIO 21 (TX) and GPIO 22 (RX), but can be changed.
3.  **Resistor:** Take your multimeter, measure between CAN H and CAN L while the system is off. You should see approximately **60 Ohms** (since two 120 Ohms are in parallel). If you see 120, one resistor is missing; if 40, there is an extra one.

---

<br>

<div align="center">

| [![](https://img.shields.io/badge/🏠_Home-333?style=for-the-badge)](./README.md) | [![](https://img.shields.io/badge/Next_→-238636?style=for-the-badge)](./02-Protocol-Arbitration.md) |
| :---: | :---: |
| **Main Menu** | **Chapter 2: Arbitration and Protocol** |

</div>