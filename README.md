# SmartParking-IoT – Akıllı Otopark Sistemi

Sakarya Üniversitesi BSM 313 Nesnelerin İnterneti ve Uygulamaları dersi projesi.
Dört park yerli bir otopark maketinde park yerlerini izleyen, NFC kartla rezervasyonlu giriş sağlayan
ve izinsiz parkı alarmla bildiren ESP32 tabanlı IoT sistemi.

**Ekip:** Uğur Gökmen (gömülü yazılım, donanım) · Sude Nur Temuçin (web paneli, ağ, bulut, mobil uygulama)

## Özellikler

- Mikroanahtarlarla park yeri algılama; her yer için BOŞ / REZERVE / DOLU / YANLIŞ PARK durum makinesi
- RC522 ile NFC kart doğrulama, SG90 servolarla giriş ve çıkış bariyeri
- WS2812 LED, OLED ekran ve buzzer ile yerinde bilgilendirme
- Cihazın kendi sunduğu web paneli ve REST API (`/api/status`, `/api/reserve`, `/api/cancel` …)
- Wi-Fi yoksa "Otopark-ESP" erişim noktası ve captive portal
- Firebase Realtime Database'e durum gönderimi, mobil uygulamadan uzaktan izleme
- 6 aylık sentetik geçmiş veri ve analiz paneli

## Klasörler

| Klasör | İçerik |
|---|---|
| `SmartParking/` | ESP32 Arduino kodu (`SmartParking.ino` ve modüller) |
| `MobilUygulama/` | MIT App Inventor projesi (`.aia`) |
| `scripts/` | Sentetik veri üretici (Python), analiz paneli (HTML), özet CSV'ler |

## Kurulum (ESP32)

1. Arduino IDE'de **esp32 by Espressif** kart paketini kurun, kart olarak **ESP32 Dev Module** seçin.
2. Kütüphane Yöneticisi'nden şunları kurun: **MFRC522**, **Adafruit SSD1306**, **Adafruit GFX**, **Adafruit NeoPixel**.
3. `SmartParking/secrets.h.example` dosyasını aynı klasöre `secrets.h` adıyla kopyalayıp Wi-Fi ve Firebase bilgilerinizi yazın.
4. `SmartParking/SmartParking.ino` dosyasını açıp karta yükleyin. Seri monitör hızı 115200.

Pin bağlantıları `SmartParking/Config.h` dosyasındadır, test senaryoları `SmartParking/TEST_PLAN.md` dosyasındadır.

## Güvenlik notu

Wi-Fi şifresi ve Firebase adresi depoya eklenmez; `secrets.h` `.gitignore` içindedir.
