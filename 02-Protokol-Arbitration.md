<div align="center">

| [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) | [![](https://img.shields.io/badge/Language-English-blue?style=for-the-badge&logo=usa&logoColor=white)](./README.md) |
| :---: | :---: |

</div>

---

# ⚖️ Bölüm 2: Tahkim (Arbitration) ve Protokol Mantığı

Bir toplantı odasında 10 kişinin aynı anda konuşmaya başladığını düşünün. Kaos olur değil mi?
CAN Bus'ta bu kaos, **"Non-Destructive Arbitration" (Veri Bozmayan Tahkim)** mekanizmasıyla çözülür.

Sistem şu kurala dayanır: **"ID numarası en KÜÇÜK olan, en BÜYÜK önceliğe sahiptir."**

---

## 2.1 Tahkim Nasıl Çalışır? 🥊

Bölüm 1'de öğrendiğimiz **"0 (Dominant)"** ve **"1 (Recessive)"** kuralını hatırlayın. 0 her zaman 1'i yener.

İki cihaz (Node A ve Node B) aynı anda mesaj göndermeye başlasın:

1.  Her iki cihaz da gönderdiği biti aynı anda dinler (Loopback).
2.  **Node A:** `ID: 0x125` (Binary: ...001) gönderiyor.
3.  **Node B:** `ID: 0x124` (Binary: ...000) gönderiyor.
4.  İlk bitler aynıdır, sorun yok.
5.  Son bite gelindiğinde Node A hatta "1" basar, Node B ise "0" basar.
6.  Hat fiziksel olarak "0" olur.
7.  **Node A şok olur:** "Ben 1 gönderdim ama hatta 0 görüyorum! Biri beni ezdi."
8.  **Sonuç:** Node A derhal susar ve dinlemeye geçer (Lost Arbitration). Node B ise hiçbir şey olmamış gibi mesajını tamamlar.

> **Özet:** Düşük ID'ye sahip acil mesajlar (Örn: ABS Fren Sistemi), yüksek ID'li mesajları (Örn: Radyo Sesi) her zaman susturur.

```mermaid
sequenceDiagram
    participant Bus as CAN Bus Hattı
    participant NodeA as Node A (ID: 0x125)
    participant NodeB as Node B (ID: 0x124)

    Note over NodeA, NodeB: İkisi de aynı anda başlar
    NodeA->>Bus: Bit 1 (Aynı)
    NodeB->>Bus: Bit 1 (Aynı)
    NodeA->>Bus: ...
    NodeB->>Bus: ...
    
    Note over Bus: Kritik An! Son Bit Farklı
    NodeA->>Bus: Gönderilen: 1 (Recessive)
    NodeB->>Bus: Gönderilen: 0 (Dominant)
    
    Note over Bus: Hat Durumu: 0 (Dominant Kazandı)
    
    NodeA->>NodeA: Okunan: 0 (HATA! Ben 1 yollamıştım)
    Note over NodeA: SUSAR ve DİNLER (Kaybetti)
    
    NodeB->>Bus: Veri göndermeye devam eder...
    Note over NodeB: KAZANDI (Mesajı iletildi)
```

---

## 2.2 CAN Mesaj Çerçevesi (Frame) 🖼️

Bir CAN paketi, sadece veriden ibaret değildir. Tren vagonları gibi bölümleri vardır.

| Bölüm | Bit Sayısı | Açıklama |
| :--- | :--- | :--- |
| **SOF (Start of Frame)** | 1 | "Dikkat mesaj başlıyor" (Dominant 0). |
| **ID (Identifier)** | 11 veya 29 | Mesajın kimliği ve önceliği. |
| **RTR (Remote Req)** | 1 | Veri mi istiyorum (1), Veri mi yolluyorum (0)? |
| **DLC (Data Length)** | 4 | Verinin uzunluğu (0-8 Byte). |
| **DATA** | 0-64 (8 Byte) | Asıl taşınan yük. (CAN FD ile 64 byte'a çıkabilir). |
| **CRC** | 15 | Hata kontrol kodu. Veri bozuldu mu? |
| **ACK** | 2 | "Mesajı aldım" onayı. |
| **EOF (End of Frame)** | 7 | Mesaj bitişi (Hepsi Recessive 1). |

---

## 2.3 Standart vs Genişletilmiş (Standard vs Extended) 📏

İki tür CAN standardı vardır. Neyse ki ESP32 TWAI ikisini de destekler.

1.  **Standard Frame (CAN 2.0A):**
    * **11-bit ID** kullanır.
    * 0x000 ile 0x7FF arasında ID alabilir (2048 farklı mesaj).
    * Çoğu binek araç ve basit sensörler bunu kullanır.

2.  **Extended Frame (CAN 2.0B):**
    * **29-bit ID** kullanır.
    * Milyonlarca farklı ID tanımlanabilir.
    * Kamyonlar, iş makineleri (J1939 Protokolü) bunu kullanır.

> **🛠️ Saha İpucu:** Eğer J1939 konuşan bir iş makinesinden veri okuyacaksanız, TWAI ayarlarında `twai_general_config_t` içindeki modu Extended olarak ayarlamalısınız.

---

## 2.4 ACK Mekanizması: "Beni Duyan Var mı?" 👂

UART'ta veriyi boşluğa bağırırsınız, kimse duydu mu bilemezsiniz. CAN Bus'ta ise **kesin bilgi** vardır.

1.  Gönderici (Transmitter), **ACK Slot** denen anda hatta **1 (Recessive)** basar ve bekler.
2.  Mesajı başarıyla alan ve CRC hatası bulmayan **TÜM cihazlar**, o anda hatta saldırıp **0 (Dominant)** basarlar.
3.  Gönderici hatta bakar: "Ben 1 yolladım ama hat 0 oldu. Harika! En az bir kişi beni duydu."
4.  Eğer hat 1 (Recessive) kalırsa? **ACK Error!** Kimse beni duymadı demektir. Gönderici mesajı tekrar dener.

> **⚠️ Önemli:** ACK, "Mesajı anladım ve işleme koydum" demek değildir. Sadece "Mesaj fiziksel olarak bana ulaştı ve bozuk değil" demektir.

---

## ✅ Özet

1.  **Kural:** Düşük ID = Yüksek Öncelik. 0x100, 0x101'i her zaman yener.
2.  **Çarpışma:** Yoktur. Tahkim (Arbitration) vardır. Veri asla kaybolmaz.
3.  **ACK:** Gönderici, mesajın ulaştığından donanımsal olarak emin olur.
4.  **DLC:** Bir CAN paketinde en fazla 8 Byte veri olabilir (Klasik CAN). Büyük veriler (Örn: Yazı) parçalanarak gönderilir.

---

<br>

<div align="center">

| [![](https://img.shields.io/badge/←_Geri-gray?style=for-the-badge)](./01-Fiziksel-Katman.md) | [![](https://img.shields.io/badge/🏠_Ana_Sayfa-333?style=for-the-badge)](./README.tr.md) | [![](https://img.shields.io/badge/İleri_→-238636?style=for-the-badge)](./03-TWAI-Entegrasyon.md) |
| :---: | :---: | :---: |
| **Bölüm 1: Fiziksel Katman** | **Menüye Dön** | **Bölüm 3: ESP32 Kodlama ve Filtreler** |

</div>