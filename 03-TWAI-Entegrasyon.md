<div align="center">

| [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) | [![](https://img.shields.io/badge/Language-English-blue?style=for-the-badge&logo=usa&logoColor=white)](./README.md) |
| :---: | :---: |

</div>

---

# 💻 Bölüm 3: ESP32 TWAI (CAN) Kodlama ve Filtreleme

Çoğu Arduino kütüphanesi CAN Bus'ı basitleştirir ama endüstriyel özelliklerini gizler. Biz, ESP32'nin kendi profesyonel sürücüsü olan `#include "driver/twai.h"` kütüphanesini kullanacağız.

Bu bölümde, işlemciyi yormadan (CPU-offload) veri akışını nasıl yöneteceğimizi öğreneceğiz.

---

## 3.1 Kurulum: 3 Ayaklı Yapı 🏗️

TWAI sürücüsü başlatılırken 3 farklı ayar yapısı (struct) ister. Bunları doğru kurmak hayati önem taşır.

1.  **General Config:** Hangi pinleri kullanacağız? Mod ne olacak (Normal, Listen Only)?
2.  **Timing Config:** Hız ne olacak (250K, 500K, 1M)?
3.  **Filter Config:** Hangi mesajları içeri alacağız?

```cpp
#include "driver/twai.h"

// Pin Tanımları (SN65HVD230'a gidenler)
#define TX_PIN 21
#define RX_PIN 22

void setup() {
  Serial.begin(115200);

  // 1. Genel Ayarlar
  twai_general_config_t g_config = TWAI_GENERAL_CONFIG_DEFAULT(TX_PIN, RX_PIN, TWAI_MODE_NORMAL);

  // 2. Zamanlama (Örn: 500 kbps)
  twai_timing_config_t t_config = TWAI_TIMING_CONFIG_500KBITS();

  // 3. Filtre (Şimdilik hepsini kabul et - Open)
  twai_filter_config_t f_config = TWAI_FILTER_CONFIG_ACCEPT_ALL();

  // Sürücüyü Yükle
  if (twai_driver_install(&g_config, &t_config, &f_config) == ESP_OK) {
    printf("Sürücü yüklendi\n");
  } else {
    printf("Sürücü hatası!\n");
    return;
  }

  // Sürücüyü Başlat
  if (twai_start() == ESP_OK) {
    printf("TWAI Başladı\n");
  }
}
```

---

## 3.2 Veri Gönderme (Queuing) 📤

CAN Bus'ta "hemen gönder" diye bir şey yoktur. "Sıraya koy" vardır. Donanım, hat müsait olduğunda (Arbitration kazanıldığında) gönderir.

```cpp
void send_message() {
  twai_message_t message;
  
  message.identifier = 0x123; // Mesaj ID'si
  message.extd = 0;           // Standard Frame (11-bit)
  message.data_length_code = 4; // 4 Byte Veri
  
  message.data[0] = 0xDE;
  message.data[1] = 0xAD;
  message.data[2] = 0xBE;
  message.data[3] = 0xEF;

  // Mesajı kuyruğa at (Maksimum 1000ms bekle)
  if (twai_transmit(&message, pdMS_TO_TICKS(1000)) == ESP_OK) {
    printf("Kuyruğa eklendi\n");
  } else {
    printf("Hata! Kuyruk dolu veya hat kopuk.\n");
  }
}
```

---

## 3.3 Filtreleme Sanatı: Mask ve Code 🎭

İşte CAN Bus'ın en kafa karıştıran ama en gerekli kısmı.
Donanım şu mantıkla çalışır: **"Gelen ID, benim Code'uma benziyor mu? Ama sadece Mask'ın izin verdiği yerlere bakarım."**

* **Acceptance Code:** "Görmek istediğimiz ideal ID".
* **Acceptance Mask:** "Hangi bitleri önemsemiyorum?" (1 = Önemsiz / Don't Care, 0 = Eşleşmek Zorunda).

### Örnek Senaryo:
Sadece **0x100** ile **0x10F** arasındaki mesajları almak istiyoruz (Motor verileri).
Binary: `000 0001 0000` (0x100) ile `000 0001 1111` (0x10F).

* Değişmeyen kısım (Zorunlu): İlk 7 bit (`000 0001`).
* Değişen kısım (Önemsiz): Son 4 bit (`xxxx`).

**Hesaplama:**
* **Code:** `0x100` (Taban ID) -> Binary: `001 0000 0000` (Sola dayalı, 32-bit kaydırma gerekir).
* **Mask:** Son 4 biti "1" yap (Önemsiz).

```cpp
// Sadece 0x100 - 0x10F arasını kabul et
twai_filter_config_t f_config = {
    .acceptance_code = (0x100 << 21), // Standard Frame sola dayalıdır
    .acceptance_mask = ~(0xF << 21),  // Sadece ilgili bitleri 0 yap (Match)
    .single_filter = true
};
```

> **🛠️ Saha Tecrübesi:** Filtreleri yanlış ayarlarsanız hiçbir veri gelmez. Başlangıçta `TWAI_FILTER_CONFIG_ACCEPT_ALL()` kullanın. Sistem çalıştığında filtreleri daraltın.

---

## 3.4 Asenkron Okuma (Alerts) 🚨

Sürekli `twai_receive()` ile döngüde beklemek amatörcedir. TWAI sürücüsü bize **Alert (Olay)** sistemi sunar. "Veri geldiğinde bana haber ver."

```cpp
void loop() {
  uint32_t alerts;
  
  // Olay var mı diye kontrol et (Hemen dön, bloklama yapma)
  twai_read_alerts(&alerts, 0);

  if (alerts & TWAI_ALERT_RX_DATA) {
    // Yaşasın! Yeni veri var.
    twai_message_t rx_msg;
    twai_receive(&rx_msg, 0); // Kuyruktan çek
    
    printf("Gelen ID: 0x%X, Veri: %d\n", rx_msg.identifier, rx_msg.data[0]);
  }
  
  if (alerts & TWAI_ALERT_BUS_OFF) {
    printf("KRİTİK HATA! Cihaz hattan atıldı. (Bus Off)\n");
    // Otomatik kurtarma başlatılabilir...
  }
}
```

---

## ✅ Özet

1.  **Kütüphane:** Arduino kütüphaneleri yerine `driver/twai.h` kullanın. Tam kontrol sağlar.
2.  **Yapı:** Config -> Install -> Start sıralamasını bozmayın.
3.  **Filtre:** Mask bit'i **1** ise "Ne gelirse gelsin (Don't Care)", **0** ise "Code ile birebir aynı olmalı" demektir.
4.  **Loop:** `twai_receive()` komutunu bir `if (alerts)` bloğu içine alın. Boşuna CPU harcamayın.

---

<br>

<div align="center">

| [![](https://img.shields.io/badge/←_Geri-gray?style=for-the-badge)](./02-Protokol-Arbitration.md) | [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) | [![](https://img.shields.io/badge/İleri_→-238636?style=for-the-badge)](./04-Hata-Yonetimi-OBD2.md) |
| :---: | :---: | :---: |
| **Bölüm 2: Arbitration** | **Menüye Dön** | **Bölüm 4: Hata Yönetimi ve OBD-II** |

</div>