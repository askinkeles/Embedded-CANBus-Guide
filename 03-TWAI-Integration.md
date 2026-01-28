<div align="center">

| [![](https://img.shields.io/badge/🏠_Home-333?style=for-the-badge)](./README.md) | [![](https://img.shields.io/badge/Dil-Türkçe-red?style=for-the-badge&logo=turkey&logoColor=white)](./03-TWAI-Entegrasyon.md) |
| :---: | :---: |

</div>

---

# 💻 Chapter 3: ESP32 TWAI (CAN) Coding and Filtering

Most Arduino libraries simplify CAN Bus but hide its industrial features. We will use ESP32's own professional driver library, `#include "driver/twai.h"`.

In this chapter, we will learn how to manage data flow without drowning the processor (CPU-offload).

---

## 3.1 Setup: The 3-Legged Structure 🏗️

When initializing the TWAI driver, it requires 3 different configuration structures (structs). Setting these up correctly is vital.

1.  **General Config:** Which pins will we use? What is the mode (Normal, Listen Only)?
2.  **Timing Config:** What is the speed (250K, 500K, 1M)?
3.  **Filter Config:** Which messages will we let in?

```cpp
#include "driver/twai.h"

// Pin Definitions (Connected to SN65HVD230)
#define TX_PIN 21
#define RX_PIN 22

void setup() {
  Serial.begin(115200);

  // 1. General Config
  twai_general_config_t g_config = TWAI_GENERAL_CONFIG_DEFAULT(TX_PIN, RX_PIN, TWAI_MODE_NORMAL);

  // 2. Timing (e.g., 500 kbps)
  twai_timing_config_t t_config = TWAI_TIMING_CONFIG_500KBITS();

  // 3. Filter (Accept all for now - Open)
  twai_filter_config_t f_config = TWAI_FILTER_CONFIG_ACCEPT_ALL();

  // Install Driver
  if (twai_driver_install(&g_config, &t_config, &f_config) == ESP_OK) {
    printf("Driver installed\n");
  } else {
    printf("Driver error!\n");
    return;
  }

  // Start Driver
  if (twai_start() == ESP_OK) {
    printf("TWAI Started\n");
  }
}
```

---

## 3.2 Sending Data (Queuing) 📤

In CAN Bus, there is no such thing as "send immediately". There is only "queue it". The hardware sends it when the bus is free (when Arbitration is won).

```cpp
void send_message() {
  twai_message_t message;
  
  message.identifier = 0x123; // Message ID
  message.extd = 0;           // Standard Frame (11-bit)
  message.data_length_code = 4; // 4 Bytes of Data
  
  message.data[0] = 0xDE;
  message.data[1] = 0xAD;
  message.data[2] = 0xBE;
  message.data[3] = 0xEF;

  // Add message to queue (Wait max 1000ms)
  if (twai_transmit(&message, pdMS_TO_TICKS(1000)) == ESP_OK) {
    printf("Queued for transmission\n");
  } else {
    printf("Error! Queue full or bus disconnected.\n");
  }
}
```

---

## 3.3 The Art of Filtering: Mask and Code 🎭

This is the most confusing yet essential part of CAN Bus.
The hardware works with this logic: **"Does the incoming ID look like my Code? But I only look at the bits permitted by the Mask."**

* **Acceptance Code:** "The ideal ID we want to see".
* **Acceptance Mask:** "Which bits do I not care about?" (1 = Don't Care, 0 = Must Match).

### Example Scenario:
We want to accept only messages between **0x100** and **0x10F** (Engine data).
Binary: `000 0001 0000` (0x100) to `000 0001 1111` (0x10F).

* Constant part (Mandatory): First 7 bits (`000 0001`).
* Variable part (Don't Care): Last 4 bits (`xxxx`).

**Calculation:**
* **Code:** `0x100` (Base ID) -> Binary: `001 0000 0000` (Left aligned, requires 32-bit shift).
* **Mask:** Set the last 4 bits to "1" (Don't Care).

```cpp
// Accept only 0x100 - 0x10F range
twai_filter_config_t f_config = {
    .acceptance_code = (0x100 << 21), // Standard Frame is left aligned
    .acceptance_mask = ~(0xF << 21),  // Set only relevant bits to 0 (Match)
    .single_filter = true
};
```

> **🛠️ Field Tip:** If you set the filters incorrectly, no data will arrive. Use `TWAI_FILTER_CONFIG_ACCEPT_ALL()` initially. Narrow down the filters once the system is working.

---

## 3.4 Asynchronous Reading (Alerts) 🚨

Waiting in a loop with `twai_receive()` is amateurish. The TWAI driver offers us an **Alert** system. "Notify me when data arrives."

```cpp
void loop() {
  uint32_t alerts;
  
  // Check for alerts (Return immediately, do not block)
  twai_read_alerts(&alerts, 0);

  if (alerts & TWAI_ALERT_RX_DATA) {
    // Hooray! New data available.
    twai_message_t rx_msg;
    twai_receive(&rx_msg, 0); // Pull from queue
    
    printf("Received ID: 0x%X, Data: %d\n", rx_msg.identifier, rx_msg.data[0]);
  }
  
  if (alerts & TWAI_ALERT_BUS_OFF) {
    printf("CRITICAL ERROR! Device kicked off the bus. (Bus Off)\n");
    // Auto recovery can be initiated...
  }
}
```

---

## ✅ Summary

1.  **Library:** Use `driver/twai.h` instead of Arduino libraries. It provides full control.
2.  **Structure:** Do not break the Config -> Install -> Start order.
3.  **Filter:** If a Mask bit is **1**, it means "Whatever comes is fine (Don't Care)"; if **0**, it means "Must match the Code exactly".
4.  **Loop:** Wrap the `twai_receive()` command inside an `if (alerts)` block. Do not waste CPU cycles.

---

<br>

<div align="center">

| [![](https://img.shields.io/badge/←_Back-gray?style=for-the-badge)](./02-Protocol-Arbitration.md) | [![](https://img.shields.io/badge/🏠_Home-333?style=for-the-badge)](./README.md) | [![](https://img.shields.io/badge/Next_→-238636?style=for-the-badge)](./04-Error-Management-OBD2.md) |
| :---: | :---: | :---: |
| **Chapter 2: Arbitration** | **Main Menu** | **Chapter 4: Error Management and OBD-II** |

</div>