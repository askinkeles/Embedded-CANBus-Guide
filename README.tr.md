![Embedded CAN Bus Guide Banner](./images/can_banner.png)

<div align="center">

# 🚛 Endüstriyel CAN Bus (TWAI) Haberleşme Rehberi

**Otomotiv ve ağır sanayinin "Ağır Sıklet Şampiyonu" olan CAN Bus protokolünü; ESP32 TWAI donanımı, donanımsal filtreleme ve OBD-II diyagnostik özellikleriyle derinlemesine öğrenin.**

[![](https://img.shields.io/badge/Language-English-blue?style=for-the-badge&logo=usa&logoColor=white)](./README.md)
[![](https://img.shields.io/badge/Lisans-MIT-green?style=for-the-badge)](./LICENSE)
[![](https://img.shields.io/badge/Platform-ESP32%20%7C%20FreeRTOS-333?style=for-the-badge&logo=espressif&logoColor=white)](https://www.espressif.com/)

</div>

---

## 📖 Proje Hakkında

UART, I2C veya SPI nazik protokollerdir; temiz masaüstü ortamlarını severler. **CAN Bus (Controller Area Network)** ise bir savaş tankı gibidir. Elektrik motorlarının gürültüsü, yüksek manyetik alanlar ve metrelerce kablo karmaşası içinde hatasız çalışmak üzere tasarlanmıştır.

Bu rehber, Arduino kütüphanelerinin arkasına saklanmadan; **ESP32'nin TWAI (Two-Wire Automotive Interface)** donanımını, **Mask/Code filtreleme** mantığını ve **Arbitration (Çarpışma Önleme)** kurallarını en ince detayına kadar öğretmeyi amaçlar.

### 🎯 Neler Öğreneceksiniz?
* 🔌 **Fiziksel Katman:** Neden harici bir Transceiver (SN65HVD230) kullanıyoruz?
* ⚖️ **Arbitration:** İki cihaz aynı anda konuşursa neden veri kaybolmaz? (Demokrasi Mantığı).
* 🎭 **Donanımsal Filtre:** İşlemciyi yormadan sadece ilgili mesajları nasıl yakalarız?
* 🚗 **OBD-II Hack:** Arabanızın motor devrini ve hızını nasıl okursunuz?

---

## 📚 İçerik Haritası

Bu rehber, sıfırdan uzmanlığa giden 4 ana bölümden oluşur:

| Bölüm | Başlık | İçerik Özeti |
| :--- | :--- | :--- |
| **01** | [**🔌 Fiziksel Katman**](./01-Fiziksel-Katman.md) | TWAI vs CAN farkı, Dominant/Recessive voltajlar ve 120 Ohm sonlandırma direnci. |
| **02** | [**⚖️ Protokol & Arbitration**](./02-Protokol-Arbitration.md) | Mesaj öncelikleri, ID yapısı ve "Non-Destructive Arbitration" mekanizması. |
| **03** | [**💻 Entegrasyon & Kod**](./03-TWAI-Entegrasyon.md) | ESP32 TWAI sürücüsü kurulumu, veri kuyruklama (Queuing) ve Mask/Code filtreleri. |
| **04** | [**🕵️‍♂️ Hata & OBD-II**](./04-Hata-Yonetimi-OBD2.md) | Bus Off hatasından kurtulma ve araç diyagnostik portundan (OBD-II) veri okuma. |

---

## 🛠️ Donanım Gereksinimleri

Bu rehberdeki örnekleri uygulamak için aşağıdaki donanımlar önerilir:

* **Mikrodenetleyici:** ESP32 (Dahili TWAI kontrolcüsü içerir).
* **Transceiver:** SN65HVD230 (3.3V uyumlu) veya TJA1050 (5V - Level Shifter gerekir).
* **Kablo:** Twisted Pair (Bükümlü Çift) kablo.
* **Direnç:** 2 adet 120 Ohm direnç (Hattın başı ve sonu için).

---

## ⚡ Hızlı Başlangıç: Filtreleme Mantığı

CAN Bus'ın en kafa karıştırıcı ama en güçlü yanı filtrelemedir. İşte "Sadece 0x100 ile başlayan ID'leri al" demenin yolu:

```cpp
// 1. Yapılandırma
twai_general_config_t g_config = TWAI_GENERAL_CONFIG_DEFAULT(GPIO_NUM_21, GPIO_NUM_22, TWAI_MODE_NORMAL);
twai_timing_config_t t_config = TWAI_TIMING_CONFIG_500KBITS();

// 2. Filtre: Sadece 0x100 - 0x10F arasını kabul et
// Code: İdeal ID, Mask: Önemsiz Bitler (1 = Don't Care)
twai_filter_config_t f_config = {
    .acceptance_code = (0x100 << 21), 
    .acceptance_mask = ~(0xF << 21),
    .single_filter = true
};

// 3. Başlat
twai_driver_install(&g_config, &t_config, &f_config);
twai_start();
```

---

## 🤝 Katkıda Bulunma

Hatalı bir bilgi mi gördünüz veya eklemek istediğiniz bir "Saha Tecrübesi" mi var?
1. Bu repoyu Fork'layın.
2. Düzeltmenizi yapın.
3. **Pull Request** gönderin.

---

## 📄 Lisans

Bu proje [MIT Lisansı](./LICENSE) altında açık kaynaklıdır. Bilgi paylaştıkça çoğalır.

<div align="center">
  <sub>Savaş yaralarıyla yazılmıştır. 🛠️</sub>
</div>