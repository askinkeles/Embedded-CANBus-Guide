<div align="center">

| [![](https://img.shields.io/badge/🏠_Home-333?style=for-the-badge)](./README.md) | [![](https://img.shields.io/badge/Dil-Türkçe-red?style=for-the-badge&logo=turkey&logoColor=white)](./02-Protokol-Arbitration.md) |
| :---: | :---: |

</div>

---

# ⚖️ Chapter 2: Arbitration and Protocol Logic

Imagine 10 people in a meeting room starting to talk at the same time. Chaos, right?
In CAN Bus, this chaos is solved by the **"Non-Destructive Arbitration"** mechanism.

The system relies on this rule: **"The one with the SMALLEST ID number has the HIGHEST priority."**

---

## 2.1 How Arbitration Works 🥊

Recall the **"0 (Dominant)"** and **"1 (Recessive)"** rule we learned in Chapter 1. 0 always beats 1.

Let's assume two devices (Node A and Node B) start sending a message at the exact same time:

1.  Both devices listen to the bit they send simultaneously (Loopback).
2.  **Node A:** Sends `ID: 0x125` (Binary: ...001).
3.  **Node B:** Sends `ID: 0x124` (Binary: ...000).
4.  The first bits are identical, no problem.
5.  When they reach the last bit, Node A pushes "1" onto the line, while Node B pushes "0".
6.  The line physically becomes "0".
7.  **Node A is shocked:** "I sent a 1, but I see a 0 on the line! Someone crushed me."
8.  **Result:** Node A immediately stops and switches to listening mode (Lost Arbitration). Node B continues completing its message as if nothing happened.

> **Summary:** Urgent messages with low IDs (e.g., ABS Brake System) will always silence high ID messages (e.g., Radio Volume).

```mermaid
sequenceDiagram
    participant Bus as CAN Bus Line
    participant NodeA as Node A (ID: 0x125)
    participant NodeB as Node B (ID: 0x124)

    Note over NodeA, NodeB: Both start simultaneously
    NodeA->>Bus: Bit 1 (Same)
    NodeB->>Bus: Bit 1 (Same)
    NodeA->>Bus: ...
    NodeB->>Bus: ...
    
    Note over Bus: Critical Moment! Last Bit Differs
    NodeA->>Bus: Sent: 1 (Recessive)
    NodeB->>Bus: Sent: 0 (Dominant)
    
    Note over Bus: Bus State: 0 (Dominant Won)
    
    NodeA->>NodeA: Read: 0 (ERROR! I sent 1)
    Note over NodeA: STOPS and LISTENS (Lost)
    
    NodeB->>Bus: Continues sending data...
    Note over NodeB: WON (Message transmitted)
```

---

## 2.2 CAN Message Frame 🖼️

A CAN packet consists of more than just data. It has sections like train wagons.

| Section | Bit Count | Description |
| :--- | :--- | :--- |
| **SOF (Start of Frame)** | 1 | "Attention, message starting" (Dominant 0). |
| **ID (Identifier)** | 11 or 29 | Identity and priority of the message. |
| **RTR (Remote Req)** | 1 | Am I requesting data (1) or sending data (0)? |
| **DLC (Data Length)** | 4 | Length of data (0-8 Bytes). |
| **DATA** | 0-64 (8 Bytes) | The actual payload. (Can go up to 64 bytes with CAN FD). |
| **CRC** | 15 | Error check code. Is data corrupted? |
| **ACK** | 2 | "Message received" confirmation. |
| **EOF (End of Frame)** | 7 | End of message (All Recessive 1). |

---

## 2.3 Standard vs Extended 📏

There are two types of CAN standards. Fortunately, ESP32 TWAI supports both.

1.  **Standard Frame (CAN 2.0A):**
    * Uses **11-bit ID**.
    * IDs range from 0x000 to 0x7FF (2048 distinct messages).
    * Used by most passenger cars and simple sensors.

2.  **Extended Frame (CAN 2.0B):**
    * Uses **29-bit ID**.
    * Millions of distinct IDs can be defined.
    * Used by trucks, heavy machinery (J1939 Protocol).

> **🛠️ Field Tip:** If you are going to read data from a heavy machine speaking J1939, you must set the mode to Extended in the `twai_general_config_t` settings of TWAI.

---

## 2.4 ACK Mechanism: "Did Anyone Hear Me?" 👂

In UART, you shout data into the void, never knowing if anyone heard. In CAN Bus, there is **certainty**.

1.  The Transmitter pushes a **1 (Recessive)** onto the line during the **ACK Slot** and waits.
2.  **ALL devices** that successfully received the message and found no CRC errors attack the line at that moment and push a **0 (Dominant)**.
3.  The Transmitter looks at the line: "I sent a 1, but the line became 0. Great! At least one person heard me."
4.  What if the line remains 1 (Recessive)? **ACK Error!** It means no one heard me. The transmitter retries the message.

> **⚠️ Important:** ACK does not mean "I understood and processed the message". It only means "The message physically reached me and is not corrupt".

---

## ✅ Summary

1.  **Rule:** Low ID = High Priority. 0x100 always beats 0x101.
2.  **Collision:** Doesn't exist. There is Arbitration. Data is never lost.
3.  **ACK:** The transmitter is hardware-assured that the message arrived.
4.  **DLC:** A CAN packet can carry a maximum of 8 Bytes of data (Classic CAN). Larger data (e.g., Text) is sent in fragments.

---

<br>

<div align="center">

| [![](https://img.shields.io/badge/←_Back-gray?style=for-the-badge)](./01-Physical-Layer.md) | [![](https://img.shields.io/badge/🏠_Home-333?style=for-the-badge)](./README.md) | [![](https://img.shields.io/badge/Next_→-238636?style=for-the-badge)](./03-TWAI-Integration.md) |
| :---: | :---: | :---: |
| **Chapter 1: Physical Layer** | **Main Menu** | **Chapter 3: ESP32 Coding and Filters** |

</div>