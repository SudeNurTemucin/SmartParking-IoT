<div align="center">

# 🚗 SmartParking-IoT

### ESP32 tabanlı, NFC rezervasyonlu ve bulut bağlantılı akıllı otopark sistemi

Park yerlerini anlık izler, rezervasyonu NFC kartla eşleştirir, izinsiz parkı alarmla bildirir
ve doluluğu web paneli ile mobil uygulamada gösterir.

![ESP32](https://img.shields.io/badge/ESP32-DevKit-E7352C?logo=espressif&logoColor=white)
![Arduino](https://img.shields.io/badge/Arduino-C%2B%2B-00979D?logo=arduino&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-Realtime%20DB-FFCA28?logo=firebase&logoColor=black)
![MIT App Inventor](https://img.shields.io/badge/MIT-App%20Inventor-F7941D)
![Python](https://img.shields.io/badge/Python-3-3776AB?logo=python&logoColor=white)

**Sakarya Üniversitesi · Bilgisayar ve Bilişim Bilimleri Fakültesi**<br>
BSM 313 Nesnelerin İnterneti ve Uygulamaları · 2026 Güz<br>
Prof. Dr. Cüneyt Bayılmış · Doç. Dr. Murat İskefiyeli

<img src="docs/sunum_canli.jpg" width="820" alt="Maketin son hâli">

<sub>Sunum günü: maket, ESP32 ve breadboard bağlantılarıyla çalışan sistem</sub>

<img src="docs/web_paneli.png" height="420" alt="Web paneli">&nbsp;&nbsp;
<img src="docs/mobil_uygulama.png" height="420" alt="Mobil uygulama">

<sub>Solda cihazın kendi sunduğu web paneli, sağda MIT App Inventor ile yapılan mobil uygulama</sub>

</div>

---

## 📑 İçindekiler

1. [Proje hakkında](#-proje-hakkında)
2. [Nasıl çalışır?](#-nasıl-çalışır)
3. [Özellikler](#-özellikler)
4. [Sistem mimarisi](#-sistem-mimarisi)
5. [Donanım](#-donanım)
6. [Yazılım tasarımı](#-yazılım-tasarımı)
7. [İletişim: REST API ve Firebase](#-i̇letişim-rest-api-ve-firebase)
8. [Kurulum](#-kurulum)
9. [Kullanım ve test](#-kullanım-ve-test)
10. [Büyük veri analizi](#-büyük-veri-analizi)
11. [İş modeli](#-i̇ş-modeli)
12. [Fotoğraflar](#-fotoğraflar)
13. [Belgeler](#-belgeler)
14. [Klasör yapısı](#-klasör-yapısı)
15. [Ekip](#-ekip)
16. [Kaynaklar](#-kaynaklar)

---

## 💡 Proje hakkında

Şehirlerde sürücüler boş park yeri ararken ciddi zaman kaybeder; Shoup'un (2006) derlediği çalışmalarda bu sürenin
3,5 ile 14 dakika arasında olduğu görülmüştür. Ticari akıllı otopark sistemleri (döngü dedektörleri, kameralar)
ise küçük işletmeler ve site yönetimleri için pahalıdır.

SmartParking-IoT, bu soruna **düşük maliyetli** bir çözüm olarak geliştirildi. Toplam prototip maliyeti
**2.629,77 TL** (elektronik kısmı 1.791,77 TL). Sistem dört park yerli bir maket üzerinde çalışır:

- 🅿️ Her park yerinin dolu ya da boş olduğunu algılar.
- 📱 Sürücü web panelinden yer ayırır; ayrılan yer bir NFC karta bağlanır.
- 🔑 Girişte doğru kart okutulunca bariyer açılır.
- 🚨 Rezerve yere başka biri park ederse alarm çalar.
- ☁️ Doluluk bilgisi Firebase üzerinden mobil uygulamaya gider; sürücü otoparka gelmeden boş yer olup olmadığını görür.

Bütün kararlar ESP32'nin üzerinde verilir. İnternet kesilse bile otopark çalışmaya devam eder.

---

## 🔄 Nasıl çalışır?

Bir sürücünün rezervasyondan park etmeye kadar izlediği yol:

```mermaid
sequenceDiagram
    actor S as Sürücü
    participant W as Web paneli
    participant E as ESP32
    participant F as Firebase RTDB
    participant M as Mobil uygulama

    S->>W: Slot 2'yi rezerve et
    W->>E: POST /api/reserve?slot=2
    Note over E: Slot 2 → REZERVE<br/>boştaki bir NFC karta bağlanır
    E-->>W: 200 OK
    E->>F: PATCH /otopark (durum)
    M->>F: GET /otopark.json (2 sn'de bir)
    F-->>M: Slot 2: REZERVE
    Note over S,M: Sürücü otoparka gelir
    S->>E: NFC kartını okutur
    Note over E: Kart eşleşti → giriş bariyeri açılır<br/>15 sn içinde park etmesi beklenir
    S->>E: Park eder (mikroanahtar basılır)
    Note over E: Slot 2 → DOLU
    E->>F: PATCH /otopark (durum)
    F-->>M: Slot 2: DOLU
```

### Park yeri durumları

Her park yeri dört durumdan birindedir. Durum, yerin önündeki LED'lerin rengine, web paneline ve mobil uygulamaya aynı anda yansır.

| Durum | LED rengi | Ne zaman? |
|---|---|---|
| 🟢 **BOŞ** | Yeşil | Yerde araç yok ve rezervasyon yok |
| 🟡 **REZERVE** | Sarı | Web panelinden ayrıldı, sahibi bekleniyor (gerçek modda 15 dk, demo modunda 20 sn) |
| 🔴 **DOLU** | Kırmızı | Araç park etti |
| 🚨 **YANLIŞ PARK** | Kırmızı/turuncu yanıp söner | Rezerve yere kart okutulmadan araç girdi; buzzer çalar, OLED'de "YANLIS PARK" yazar |

Rezervasyon süresi dolarsa yer kendiliğinden yeniden BOŞ olur ve olay "zaman aşımı" olarak kaydedilir.

![Durum makinesi](docs/durum_makinesi.png)

---

## ✨ Özellikler

| | Özellik | Açıklama |
|---|---|---|
| 🅿️ | **Park yeri algılama** | Her yerde bir mikroanahtar; 300 ms'lik filtre temas titreşimlerini eler |
| 🔑 | **NFC ile giriş** | RC522 okuyucu; 4 ve 7 baytlık UID desteği, aynı kartın 2 sn içinde tekrar okunması engellenir |
| 🧾 | **Kart başına tek rezervasyon** | Her rezervasyon boştaki bir karta bağlanır; en fazla 8 kayıtlı kart |
| 🚧 | **Bariyerler** | SG90 servolarla giriş ve çıkış; yumuşak, adım adım hareket |
| 💡 | **Yerinde bilgilendirme** | WS2812 LED (her yere 2 LED), OLED'de boş yer sayısı ve uyarılar, alarm için buzzer |
| 🌐 | **Web paneli** | Cihazın kendi sunduğu panel; harici sunucu gerekmez |
| 📶 | **Ağ bağımsızlığı** | Wi-Fi'a 15 sn'de bağlanamazsa `Otopark-ESP` adlı kendi ağını ve captive portalı açar |
| ☁️ | **Bulut** | Durum Firebase Realtime Database'e yazılır; uzaktan komut kanalı hazırdır |
| 📱 | **Mobil uygulama** | Doluluğu internet üzerinden her yerden gösterir |
| 💾 | **Kalıcı bellek** | Kayıtlı kartlar ve ayarlar elektrik kesilse de silinmez (NVS) |
| 🧪 | **Donanımsız test** | Panelde simülasyon kumandası, seri monitörde test komutları |
| 📊 | **Büyük veri** | 6 aylık sentetik geçmiş veri ve HTML analiz paneli |

---

## 🏗️ Sistem mimarisi

Sistem üç katmandan oluşur:

1. **Algılama ve kontrol:** ESP32 ile sensörler, okuyucu, servolar, LED, OLED ve buzzer.
2. **Ağ:** web sunucusu, Wi-Fi / AP modu ve bulut istemcisi.
3. **Bulut ve uygulama:** web paneli, Firebase ve mobil uygulama.

![Sistem mimarisi](docs/mimari.png)

```mermaid
flowchart LR
    subgraph Cihaz["ESP32"]
        HW[HardwareManager] --> PL[ParkingLogic]
        PL --> WS[WebServerManager]
        WS --> CM[CloudManager]
    end
    Sensörler[Mikroanahtarlar<br/>RC522] --> HW
    HW --> Çıkışlar[Servolar · LED<br/>OLED · Buzzer]
    WS <-->|HTTP · REST| Panel[Web paneli]
    CM -->|HTTPS PATCH| FB[(Firebase RTDB)]
    FB -->|GET /otopark.json| Mobil[Mobil uygulama]
    FB -->|/gecmis| Analiz[Analiz paneli]
```

**Neden MQTT değil de HTTP?** Panel cihazın kendisinden sunulduğu için tarayıcı doğrudan HTTP ile konuşabiliyor.
Firebase de REST arayüzü sunduğundan ek bir broker'a gerek kalmadı. Şehir ölçeğinde binlerce cihaza
büyütüldüğünde MQTT'ye geçiş önerisi [Büyük veri](#-büyük-veri-analizi) bölümündedir.

---

## 🔌 Donanım

### Malzeme listesi

| Bileşen | Adet | Görevi |
|---|---|---|
| ESP32 DevKit (30 pin, ESP-32S) | 1 | Ana denetleyici, Wi-Fi |
| RC522 RFID/NFC modülü + kart ve anahtarlık | 1 | Kart doğrulama (13,56 MHz) |
| SG90 servo motor | 2 (+1 yedek) | Giriş ve çıkış bariyerleri |
| IC170 mikroanahtar | 4 (+2 yedek) | Park yeri sensörleri |
| WS2812 8'li LED şerit | 1 | Her park yerine 2 LED |
| 0,96" OLED (SSD1306, I²C) | 1 | Boş yer sayısı ve uyarılar |
| Aktif buzzer (low-level trigger) | 1 | Yanlış park alarmı |
| MB102 breadboard güç kartı | 1 | Servo ve LED için harici 5 V |
| 470 µF 16 V kondansatör | 2 | Servo akım dalgalanmalarına karşı |
| Breadboard, jumper kablolar, USB kablolar | — | Bağlantılar |

**Toplam prototip maliyeti: 2.629,77 TL**
- Elektronik parçalar (yedekler dahil): 1.791,77 TL
- Maket malzemeleri: 838 TL

Ayrıntılı maliyet tablosu proje raporundadır.

### Pin bağlantıları

| Bileşen | Modül pini → ESP32 | Güç / not |
|---|---|---|
| Slot 1–4 mikroanahtar | COM → GND, NO → **GPIO 32 / 33 / 13 / 14** | Dahili pull-up, harici direnç yok |
| Giriş bariyeri (SG90) | Sinyal → **GPIO 25** | Kırmızı → harici 5 V, kahverengi → ortak GND |
| Çıkış bariyeri (SG90) | Sinyal → **GPIO 26** | Kırmızı → harici 5 V, kahverengi → ortak GND |
| Aktif buzzer | I/O → **GPIO 27** | VCC → 3,3 V (low-level trigger) |
| WS2812 LED | DIN → **GPIO 16** (kartta RX2) | 5 V → harici 5 V |
| OLED (I²C) | SDA → **GPIO 21**, SCL → **GPIO 22** | VCC → 3,3 V |
| RC522 (SPI) | SDA(SS) → **5**, SCK → **18**, MOSI → **23**, MISO → **19**, RST → **4** | **VCC yalnızca 3,3 V**, IRQ boş |

> [!WARNING]
> - **RC522 yalnızca 3,3 V ile beslenmelidir.** 5 V'a ya da VIN'e bağlanırsa modül zarar görür.
> - **Ortak GND şarttır.** Servolar ve LED'ler MB102'nin harici 5 V hattından beslenir; bu kaynağın GND'si ESP32'nin GND'sine bağlanmazsa servolar titrer ya da yanlış yöne döner.
> - **WS2812'de veri kablosu DIN ucuna bağlanmalıdır, DOUT ucuna değil.**

Bütün pinler [`SmartParking/Config.h`](SmartParking/Config.h) dosyasında tanımlıdır.

### Devre şeması

![Fritzing devre şeması](docs/fritzing.png)

<sub>Fritzing kütüphanesinde mikroanahtar olmadığı için park yeri sensörleri çizimde butonla gösterilmiştir.</sub>

---

## 🧠 Yazılım tasarımı

Gömülü yazılım Arduino IDE ile C++ dilinde yazıldı ve her biri tek bir işten sorumlu modüllere ayrıldı.
Ana döngüde `delay()` kullanılmaz; servo hareket ederken de kart okunur ve web sunucusu yanıt vermeye devam eder.

| Modül | Görevi |
|---|---|
| [`HardwareManager`](SmartParking/HardwareManager.cpp) | Sensörler, servolar, LED, OLED, buzzer, RC522, seri test komutları |
| [`ParkingLogic`](SmartParking/ParkingLogic.cpp) | Durum makinesi, rezervasyon, kart eşleştirme, zaman aşımları |
| [`WebServerManager`](SmartParking/WebServerManager.cpp) | Wi-Fi / AP modu, captive portal, REST API, web paneli |
| [`CloudManager`](SmartParking/CloudManager.cpp) | Firebase'e durum gönderme, uzaktan komutları okuma |
| [`StorageManager`](SmartParking/StorageManager.cpp) | Kayıtlı kartlar ve ayarlar için kalıcı bellek (NVS) |
| [`State.h`](SmartParking/State.h) | Modüllerin ortak verisi (`GlobalParkingState`) ve JSON üretimi |
| [`WebPage.h`](SmartParking/WebPage.h) | Cihazın belleğine gömülü web paneli (HTML/CSS/JS) |

<details>
<summary><b>UML sınıf diyagramı</b></summary>

![Sınıf diyagramı](docs/sinif_diyagrami.png)

</details>

<details>
<summary><b>Kullanım durumu diyagramı</b></summary>

![Kullanım durumu diyagramı](docs/kullanim_durumu.png)

</details>

<details>
<summary><b>Rezervasyon senaryosu (UML sıralama diyagramı)</b></summary>

![Rezervasyon senaryosu](docs/rezervasyon_senaryosu.png)

</details>

---

## 📡 İletişim: REST API ve Firebase

### REST API

Bütün uç noktalar cihazın IP adresi üzerinden çağrılır, örneğin `http://192.168.1.50/api/status`. Parametreler sorgu dizesiyle gönderilir.

| Yöntem | Uç nokta | Parametreler | İşlevi |
|---|---|---|---|
| GET | `/api/status` | — | Park yerleri, bariyerler, istatistikler, son olaylar |
| GET | `/api/info` | — | Ağ adı, IP, sinyal gücü, AP modu bilgisi |
| POST | `/api/reserve` | `slot`, isteğe bağlı `card` | Park yeri rezerve eder |
| POST | `/api/cancel` | `slot` | Rezervasyonu iptal eder |
| POST | `/api/barrier` | `gate=entry` / `exit` | Bariyeri panelden açar |
| POST | `/api/config` | `timeout` (sn), `demo=1/0` | Rezervasyon süresi ve demo modu |
| GET | `/api/cards` | — | Kayıtlı kartları listeler |
| POST | `/api/cards` | `uid`, isteğe bağlı `name` | Kart ekler |
| DELETE | `/api/cards` | `uid` | Kart siler |
| POST | `/api/simulate` | `action=PARK/LEAVE/CARD`, `slot`, `uid` | Donanımsız test |

<details>
<summary><b>Örnek istekler ve yanıt</b></summary>

```bash
# 2. park yerini rezerve et
curl -X POST "http://192.168.1.50/api/reserve?slot=2"

# Giriş bariyerini aç
curl -X POST "http://192.168.1.50/api/barrier?gate=entry"

# Yeni kart kaydet
curl -X POST "http://192.168.1.50/api/cards?uid=3A%204F%201B%202C&name=Kart1"
```

`/api/status` yanıtının kısaltılmış hâli:

```json
{
  "freeSlots": 3,
  "totalSlots": 4,
  "isFull": false,
  "isApMode": false,
  "demoMode": true,
  "timeoutSec": 20,
  "wrongPark": false,
  "barrier": { "entry": false, "exit": false },
  "stats": { "reservations": 3, "timeouts": 1, "parked": 5, "wrongParks": 0 },
  "slots": [
    { "id": 1, "status": 0, "statusText": "BOS", "remainingSec": 0, "assignedCard": "" },
    { "id": 2, "status": 1, "statusText": "REZERVE", "remainingSec": 14, "assignedCard": "A1 B2 C3 D4" }
  ],
  "logs": [ { "time": 1234, "slot": 2, "type": "REZERVE", "msg": "..." } ]
}
```

</details>

### Firebase veri yapısı

```text
/otopark
 ├── durum           → /api/status ile aynı JSON (cihaz yazar)
 ├── cihazMs         → cihazın çalışma süresi
 ├── sonGuncelleme   → Firebase sunucu zamanı
 ├── komut           → {"islem": "rezerve" | "iptal", "slot": 2}  (uzaktan komut kanalı)
 └── komutSonuc      → son komutun sonucu
/gecmis              → 6 aylık sentetik veri (ozet, aylik, gunluk, saatlik, olaylar)
```

- Cihaz, durumu yalnızca bir şey değiştiğinde ve en sık **3 saniyede bir** gönderir; değişiklik olmasa da **30 saniyede bir** günceller.
- `/otopark/komut` alanını **5 saniyede bir** kontrol eder. Bu kanal, ileride mobil uygulamadan da rezervasyon yapılabilmesi için hazır tutulmaktadır.

---

## ⚙️ Kurulum

### 1. Arduino IDE ve kütüphaneler

1. Arduino IDE'ye **esp32 by Espressif Systems** kart paketini kurun ve kart olarak **ESP32 Dev Module** seçin.
2. **Kütüphane Yöneticisi**'nden şunları kurun:

| Kütüphane | Ne için? |
|---|---|
| MFRC522 | RC522 NFC okuyucu |
| Adafruit SSD1306 | OLED ekran |
| Adafruit GFX Library | OLED çizim fonksiyonları |
| Adafruit NeoPixel | WS2812 LED şerit |

### 2. Wi-Fi ve Firebase ayarları

[`SmartParking/secrets.h.example`](SmartParking/secrets.h.example) dosyasını aynı klasöre **`secrets.h`** adıyla kopyalayıp kendi bilgilerinizi yazın:

```cpp
#define WIFI_SSID_VALUE "WIFI_ADINIZ"
#define WIFI_PASS_VALUE "WIFI_SIFRENIZ"
#define FIREBASE_HOST   "PROJE-ADINIZ-default-rtdb.firebaseio.com"   // https:// olmadan
```

> [!NOTE]
> `secrets.h` `.gitignore` içindedir, GitHub'a yüklenmez. Dosya yoksa kod yine derlenir; bu durumda bulut bağlantısı kapalı kalır.

### 3. Karta yükleme

[`SmartParking/SmartParking.ino`](SmartParking/SmartParking.ino) dosyasını açın ve karta yükleyin. Seri monitörü **115200 baud**'da açın; açılışta cihazın IP adresi yazdırılır.

### 4. Mobil uygulama

[`MobilUygulama/AkilliOtopark.aia`](MobilUygulama/AkilliOtopark.aia) dosyasını [MIT App Inventor](https://ai2.appinventor.mit.edu)'da **Projects → Import project (.aia)** ile açın.
Blocks ekranındaki `FIREBASE` değişkenine kendi adresinizi yazın. Ayrıntılar [MobilUygulama/README.md](MobilUygulama/README.md) dosyasındadır.

---

## 🧪 Kullanım ve test

### Web paneline erişim

| Durum | Nasıl bağlanılır? |
|---|---|
| Cihaz Wi-Fi'a bağlı | Tarayıcıdan seri monitörde yazan IP adresine gidin |
| Wi-Fi yok (AP modu) | Telefonu **`Otopark-ESP`** ağına bağlayın (şifre: `12345678`); panel captive portal ile kendiliğinden açılır |

Panelde neler var:
- Park yerleri ve rezervasyon / iptal düğmeleri.
- Bariyerleri açma düğmeleri.
- Kayıtlı kart yönetimi.
- Rezervasyon süresi ayarı (demo modunda 20 sn, gerçek modda 15 dk).
- Doluluk grafiği ve canlı olay günlüğü.
- **Simülasyon kumandası:** donanım takılı olmadan park etme, ayrılma ve kart okutma denenebilir.

### İlk kart kaydı

1. Kartı okuyucuya okutun. Seri monitörde şunlar çıkar:
   ```
   [RC522 OKUNDU] Fiziksel NFC Kart UID: 3A 4F 1B 2C
   [NFC RET] Kayitsiz yetkisiz kart!
   ```
   Kart henüz kayıtlı olmadığı için reddedilir, bu normaldir.
2. Kartı seri monitörden `ADD_CARD 3A 4F 1B 2C Kart1` komutuyla ya da paneldeki kart yönetiminden kaydedin.
3. Panelden bir park yeri rezerve edip kartı okutun; giriş bariyeri açılır. ✅

### Seri monitör komutları

| Komut | İşlevi |
|---|---|
| `PARK 2` / `LEAVE 2` | 2. park yerini dolu / boş yapar (sensör simülasyonu) |
| `CARD` veya `NFC` | Geçerli bir kart okutulmuş gibi davranır |
| `ADD_CARD <UID> [İSİM]` | Kart kaydeder (kalıcı bellekte) |
| `DEL_CARD <UID>` | Kart siler |
| `RESET` | Simülasyonu bırakıp gerçek sensör okumasına döner |
| `STATUS` | Sensörlerin fiziksel durumunu yazdırır |
| `SERVO_TEST` · `SERVO_ENTRY` · `SERVO_EXIT` | Servoları açıp birkaç saniye sonra kapatır |
| `BUZZER_TEST` | Buzzer'ı 1,5 saniye çalar |
| `OLED_TEST` | OLED ekranı 3 saniye test eder |
| `HELP` | Komut listesini gösterir |

Test senaryoları [`SmartParking/TEST_PLAN.md`](SmartParking/TEST_PLAN.md) dosyasındadır.

---

## 📊 Büyük veri analizi

Dört park yerli maket günde yalnızca birkaç düzine olay ürettiği için, sistemin 6 ay boyunca çalıştığını varsayan
**sentetik** bir veri seti üretildi ve bir analiz paneliyle incelendi.

| | |
|---|---|
| Dönem | 15 Haziran – 11 Aralık 2026 (180 gün) |
| Kayıt | 4.320 saatlik doluluk görüntüsü, 9.691 olay |
| Boyut | ~3,2 MB JSON |
| Firebase yolu | `/gecmis` (canlı veriden ayrı) |

![Analiz paneli](docs/analiz_paneli.png)

<details>
<summary><b>Günlük doluluk eğilimi (180 gün)</b></summary>

![Günlük doluluk](docs/analiz_gunluk.png)

</details>

**Başlıca bulgular**
- **Yoğun saatler:** Hafta içi doluluk 08.00'de %60'a ulaşıyor ve 17.00'ye kadar %50'nin üzerinde kalıyor; bu saatlerin yaklaşık dörtte birinde hiç boş yer kalmıyor.
- **Mevsimsel fark:** Temmuz ve Ağustos'ta günde ortalama 8 araç park ederken Eylül'den sonra bu sayı 17–20'ye çıkıyor.
- **Rezervasyonlar:** 1.622 rezervasyonun %10,9'u zaman aşımıyla, %5,1'i iptalle düştü.

> [!IMPORTANT]
> Bu veriler gerçek ölçüm değil, simülasyondur. Amaç, sistemin böyle bir veriden hangi bilgileri çıkarabileceğini göstermektir.

### Çalıştırma

```bash
# Veri setini üret (yerel JSON ve CSV dosyaları oluşur)
python scripts/generate_firebase_history.py

# Firebase'e yükle (/gecmis verisinin ÜZERİNE YAZAR)
python scripts/generate_firebase_history.py --upload --url https://PROJE-ADINIZ-default-rtdb.firebaseio.com
```

- `--url` verilmezse adres önce `FIREBASE_DB_URL` ortam değişkeninden, sonra `SmartParking/secrets.h` dosyasından okunur.
- Betik sabit bir tohum değeriyle çalıştığı için her seferinde aynı veriyi üretir.

**Analiz paneli:** [`scripts/analiz_paneli.html`](scripts/analiz_paneli.html) dosyasını tarayıcıda açın, üstteki kutuya Firebase adresinizi yazıp **Bağlan**'a tıklayın. Adres tarayıcıda hatırlanır; isterseniz `analiz_paneli.html?db=https://...` şeklinde de verebilirsiniz.

### Şehir ölçeğine büyütme

Sistem 10.000 park yerine (2.500 cihaz) kurulursa:
- Günde yaklaşık **7,2 milyon** durum kaydı oluşur.
- Bu da yılda **2,5 TB**'ın üzerinde ham veri demektir.

Bunun için Lambda mimarisi öneriyoruz:
- Cihazlar → MQTT ağ geçidi → **Apache Kafka**
- Hız katmanı: **Spark Streaming** (anlık doluluk)
- Toplu katman: **Apache Spark** (günlük ve aylık özetler)
- Depolama: **BigQuery**

Ayrıntılar proje raporundadır.

---

## 💼 İş modeli

![İş modeli kanvası](docs/is_modeli_kanvasi.png)

**Hedef kitle**
- **B2B işletme ve site yönetimleri:** pahalı sistemlere bütçe ayıramayan apartman ve siteler, oteller, plazalar, KOBİ otoparkları
- **Kurumsal ve kamu alanları:** üniversite kampüsleri, hastaneler, belediye cep otoparkları
- **B2C sürücüler:** kayıtlı kart sahibi aboneler ve doluluğu önceden görmek isteyen misafir sürücüler

---

## 📸 Fotoğraflar

### Maketin son hâli

<table>
  <tr>
    <td align="center"><img src="docs/maket_son_demo.jpg" height="300"><br><sub>Araç ve figürlerle demo düzeni</sub></td>
    <td align="center"><img src="docs/maket_son_ustten.jpg" height="300"><br><sub>Üstten görünüm ve breadboard bağlantıları</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/maket_son_aci.jpg" height="260"><br><sub>OLED ekranlı direk, bariyerler ve kulübe</sub></td>
    <td align="center"><img src="docs/sunum_ide.jpg" height="260"><br><sub>Sunumda Arduino IDE ve seri monitörle canlı çalışma</sub></td>
  </tr>
</table>

### Yapım aşaması

<table>
  <tr>
    <td align="center"><img src="docs/maket_yandan.jpg" height="230"><br><sub>Maket zemini, yandan</sub></td>
    <td align="center"><img src="docs/maket_ustten.jpg" height="230"><br><sub>Maket zemini, üstten</sub></td>
  </tr>
  <tr>
    <td align="center"><img src="docs/test_mikroanahtar.jpg" height="230"><br><sub>Mikroanahtarların breadboard üzerinden testi</sub></td>
    <td align="center"><img src="docs/test_oled_buzzer_servo.jpg" height="230"><br><sub>OLED, buzzer ve servo testi</sub></td>
  </tr>
  <tr>
    <td align="center" colspan="2"><img src="docs/yapim_elektronik.jpg" height="320"><br><sub>Mikroanahtarların, servoların ve kulübenin makete yerleştirilmesi</sub></td>
  </tr>
</table>

<!-- TODO: demo videosu eklenecek -->

---

## 📄 Belgeler

| Belge | Açıklama |
|---|---|
| [Proje raporu (PDF)](Belgeler/Akilli_Otopark_Sistemi_Proje_Raporu.pdf) | Tasarım, donanım, yazılım, büyük veri analizi, iş modeli, testler ve ESP32 kodları |
| [Sunum (PDF)](Belgeler/Akilli_Otopark_Sistemi_Sunum.pdf) | Proje sunumunda kullanılan 15 slayt |
| [Poster (PDF)](Belgeler/Poster_Akilli_Otopark.pdf) · [PNG](Belgeler/Poster_Akilli_Otopark.png) | A3 proje posteri |

---

## 📁 Klasör yapısı

```text
SmartParking-IoT/
├── SmartParking/              ESP32 kodu (Arduino)
│   ├── SmartParking.ino       Giriş noktası: setup() ve loop()
│   ├── Config.h               Pinler, süreler, sabitler
│   ├── State.h                Ortak veri yapısı ve JSON üretimi
│   ├── HardwareManager.*      Donanım sürücüleri ve seri komutlar
│   ├── ParkingLogic.*         Otopark kuralları ve durum makinesi
│   ├── WebServerManager.*     Web sunucusu, REST API, AP modu
│   ├── CloudManager.*         Firebase bağlantısı
│   ├── StorageManager.*       Kalıcı bellek (NVS)
│   ├── WebPage.h              Gömülü web paneli
│   ├── TEST_PLAN.md           Test senaryoları
│   └── secrets.h.example      Örnek ayar dosyası
├── MobilUygulama/             MIT App Inventor projesi (.aia) ve açıklaması
├── scripts/                   Sentetik veri üretici, analiz paneli, özet CSV'ler
├── Belgeler/                  Proje raporu, sunum ve poster (PDF)
└── docs/                      README görselleri
```

---

## 👥 Ekip

| | Üye | Öğrenci no | Sorumluluk |
|---|---|---|---|
| 🔧 | **Uğur Gökmen** | B241210053 | Gömülü yazılım, donanım ve devre (Fritzing), iş modeli kanvası, büyük veri analizi |
| 🌐 | **Sude Nur Temuçin** | B241210108 | Web paneli ve REST API, ağ (AP modu, captive portal), Firebase bağlantısı, mobil uygulama, proje raporu |

---

## 📚 Kaynaklar

- Al-Fuqaha, A., Guizani, M., Mohammadi, M., Aledhari, M. ve Ayyash, M. (2015). Internet of Things: A survey on enabling technologies, protocols, and applications. *IEEE Communications Surveys & Tutorials, 17*(4), 2347–2376.
- Finkenzeller, K. (2010). *RFID handbook: Fundamentals and applications in contactless smart cards, radio frequency identification and near-field communication* (3. baskı). Wiley.
- Gubbi, J., Buyya, R., Marusic, S. ve Palaniswami, M. (2013). Internet of Things (IoT): A vision, architectural elements, and future directions. *Future Generation Computer Systems, 29*(7), 1645–1660.
- Kreps, J., Narkhede, N. ve Rao, J. (2011). Kafka: A distributed messaging system for log processing. *Proceedings of the NetDB Workshop (NetDB'11)*, 1–7.
- Lee, E. A. ve Seshia, S. A. (2017). *Introduction to embedded systems: A cyber-physical systems approach* (2. baskı). MIT Press.
- Lin, T., Rivano, H. ve Le Mouël, F. (2017). A survey of smart parking solutions. *IEEE Transactions on Intelligent Transportation Systems, 18*(12), 3229–3253.
- Marz, N. ve Warren, J. (2015). *Big data: Principles and best practices of scalable realtime data systems*. Manning.
- Osterwalder, A. ve Pigneur, Y. (2010). *Business model generation: A handbook for visionaries, game changers, and challengers*. Wiley.
- Shoup, D. C. (2006). Cruising for parking. *Transport Policy, 13*(6), 479–486.
- Zaharia, M. vd. (2016). Apache Spark: A unified engine for big data processing. *Communications of the ACM, 59*(11), 56–65.

---

<div align="center">
<sub>Sakarya Üniversitesi · BSM 313 Nesnelerin İnterneti ve Uygulamaları · 2026</sub>
</div>
