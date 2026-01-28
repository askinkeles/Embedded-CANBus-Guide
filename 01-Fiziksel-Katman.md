<div align="center">

| [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) | [![](https://img.shields.io/badge/Language-English-blue?style=for-the-badge&logo=usa&logoColor=white)](./README.md) |
| :---: | :---: |

</div>

---

# 🚛 Bölüm 1: Fiziksel Katman ve TWAI Donanımı

UART, I2C veya SPI nazik protokollerdir; masaüstünde, temiz ortamlarda çalışırlar.
**CAN Bus (Controller Area Network)** ise savaş alanıdır. Elektrik motorlarının gürültüsü, yüksek manyetik alanlar ve metrelerce kablo karmaşası içinde hatasız çalışmak üzere tasarlanmıştır.

Bu bölümde, ESP32'nin bu "Tank" gibi protokole nasıl bağlandığını göreceğiz.

---

## 1.1 İsim Karmaşası: CAN mi, TWAI mi? 🤔

ESP32 dokümanlarında "CAN" kelimesini ararsanız bulamazsınız. Onun yerine **TWAI (Two-Wire Automotive Interface)** yazar.
* **Sebep:** "CAN" ismi Bosch firmasının ticari markasıdır. Espressif lisans ücreti ödememek için ismini değiştirmiştir.
* **Gerçek:** TWAI donanımı, **CAN 2.0B** standartlarıyla %100 uyumludur. Gönül rahatlığıyla kullanabilirsiniz.

---

## 1.2 "Controller" ve "Transceiver" Farkı 🔌

CAN Bus dünyasında en çok yapılan hata, ESP32 pinlerini doğrudan hatta bağlamaya çalışmaktır. Bu çalışmaz (veya yanar). Sistem iki parçadan oluşur:

1.  **CAN Controller (Beyin):**
    * ESP32'nin **içindedir** (TWAI Donanımı).
    * Veri paketlerini hazırlar, hataları sayar, öncelik (arbitration) yönetimini yapar.
    * Çıkışı: **TX** ve **RX** (TTL Seviyesi, 0V - 3.3V).

2.  **CAN Transceiver (Kas):**
    * ESP32'nin **dışında** olmak zorundadır (Örn: `SN65HVD230` veya `TJA1050`).
    * ESP32'den gelen dijital sinyali (TX/RX), kablodaki **Diferansiyel Voltajlara** (CAN_H / CAN_L) çevirir.
    * Yüksek voltaj koruması sağlar.

> **⚠️ Kritik Uyarı (Voltaj Seviyesi):**
> Piyasada en çok bulunan **TJA1050** çipi 5V ile çalışır. ESP32 (3.3V) ile kullanırken dikkatli olunmalıdır.
> ESP32 için en güvenli ve modern seçenek **SN65HVD230** (3.3V) modülüdür.

---

## 1.3 Diferansiyel Voltajlar: "Tahterevalli Mantığı" ⚖️

CAN Bus, RS-485 gibi diferansiyel sinyal kullanır ama mantığı biraz farklıdır. Hattın durumu voltaj farkına göre belirlenir.

| Mantıksal Durum | CAN Terminolojisi | CAN High (V) | CAN Low (V) | Fark (Diff) | Anlamı |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Logic 0** | **Dominant (Baskın)** | 3.5V | 1.5V | 2.0V | "Ben buradayım!" (Aktif) |
| **Logic 1** | **Recessive (Çekinik)** | 2.5V | 2.5V | 0V | "Sessizlik" (Pasif) |

* **Neden "Dominant"?** Eğer bir cihaz hatta "0" (Dominant) basıyorsa, başka bir cihaz "1" (Recessive) basmaya çalışsa bile hat fiziksel olarak "0" olur. Bu, **Çarpışma Önleme (Collision Avoidance)** sisteminin temelidir. 0 her zaman 1'i ezer.

```mermaid
graph LR
    subgraph ESP32_NODE [ESP32 Node 1]
    CPU1[TWAI Controller] -- TX/RX --> TR1[SN65HVD230\nTransceiver]
    end

    subgraph DEVICE_NODE [Motor Sürücü Node 2]
    TR2[Transceiver] -- TX/RX --> CPU2[MCU]
    end

    TR1 -- CAN H (Green) --> BUS_H[Ana Hat (+)]
    TR1 -- CAN L (Blue) --> BUS_L[Ana Hat (-)]
    
    BUS_H --- TR2
    BUS_L --- TR2

    RES1[120Ω\nSonlandırma] --- BUS_H
    RES1 --- BUS_L
    
    RES2[120Ω\nSonlandırma] --- BUS_H
    RES2 --- BUS_L

    style BUS_H fill:#ffeb3b,stroke:#fbc02d,stroke-width:4px
    style BUS_L fill:#4fc3f7,stroke:#0288d1,stroke-width:4px
    style TR1 fill:#ffccbc,stroke:#d84315
    style RES1 fill:#e0e0e0,stroke:#616161
```

---

## 1.4 Sonlandırma Direnci (Termination Resistor) 🛑

CAN hattının en başına ve en sonuna **120 Ohm** direnç takılması **zorunludur**.

* **Sebep:** Sinyal Yansıması (Signal Reflection). Kablonun ucuna gelen elektrik sinyali, duvara çarpan ses gibi geri döner (Echo). Bu yankı, asıl veriyi bozar. 120 Ohm direnç, bu enerjiyi ısıya çevirerek yutulmasını sağlar (Sünger görevi görür).
* **Kural:** Sadece hattın iki ucunda olmalıdır. Ara cihazlarda (Stub) direnç olmaz!

---

## 1.5 Kablolama Kuralları 📏

1.  **Twisted Pair (Bükümlü Çift):** CAN_H ve CAN_L kabloları birbirine sarılı olmalıdır. Manyetik gürültü iki kabloyu da aynı anda etkiler ve diferansiyel fark değişmez (Common Mode Rejection).
2.  **Stub Uzunluğu:** Ana hattan cihaza giden "saplama" kabloları (Stub) mümkün olduğunca kısa olmalıdır (< 30cm). Uzun saplamalar sinyal bozulmasına yol açar.
3.  **Topraklama:** Diferansiyel olsa da, cihazların GND seviyeleri arasında uçurum olmamalıdır. Uzun mesafelerde bir GND hattı da taşınması önerilir.

---

## ✅ Özet: İlk Kurulum Kontrol Listesi

1.  **Çip Seçimi:** ESP32 için 3.3V uyumlu **SN65HVD230** modülünü edinin.
2.  **Pin Seçimi:** ESP32'de herhangi iki GPIO'yu TX/RX olarak atayabilirsiniz (Matrix Switch). Varsayılanlar genelde GPIO 21 (TX) ve GPIO 22 (RX)'dir ama değiştirilebilir.
3.  **Direnç:** Multimetreyi alın, sistem kapalıyken CAN H ve CAN L arasını ölçün. Yaklaşık **60 Ohm** görmelisiniz (İki tane 120 Ohm paralel olduğu için). Eğer 120 okuyorsanız bir direnç eksiktir, 40 okuyorsanız fazladır.

---

<br>

<div align="center">

| [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) | [![](https://img.shields.io/badge/İleri_→-238636?style=for-the-badge)](./02-Protokol-Arbitration.md) |
| :---: | :---: |
| **Ana Menü** | **Bölüm 2: Arbitration ve Protokol** |

</div>