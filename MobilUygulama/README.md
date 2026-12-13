# Akıllı Otopark – Mobil Uygulama (MIT App Inventor)

Sürücünün otoparkın doluluğunu her yerden izlemesi için hazırlanan Android uygulaması.

## Ne yapar?

- 2 saniyede bir Firebase Realtime Database'deki `/otopark.json` adresini okur.
- Boş yer sayısını ve 4 park yerinin durumunu renkli düğmelerle gösterir:
  BOŞ, REZERVE (kalan süreyle), DOLU, YANLIŞ PARK.
- Firebase internetten erişilebildiği için telefonun cihazla aynı Wi-Fi ağında olması gerekmez.

Uygulama izleme amaçlıdır; rezervasyon ve iptal web paneli üzerinden yapılır.
Projede `/otopark/komut` kanalına komut gönderen bloklar (`komutGonder`, `slotTiklandi`)
ileride mobil rezervasyon eklenebilmesi için hazır tutulmuştur, şu an hiçbir düğmeye bağlı değildir.

## Kullanılan bileşenler

| Bileşen | Görevi |
|---|---|
| `WebDurum` (Web) | Firebase REST arayüzünden durumu okur |
| `WebKomut` (Web) | Komut kanalı (şu an kullanılmıyor) |
| `Saat` (Clock, 2000 ms) | Durumu düzenli aralıklarla yeniler |
| `BtnSlot1-4` (Button) | Park yerlerinin durumunu renk ve yazıyla gösterir |
| `Bildirim` (Notifier) | Rezervasyon onay penceresi (komut kanalıyla birlikte hazır tutuluyor) |

Hazır Firebase bileşeni yerine Web bileşeni kullanıldı; böylece uygulama ESP32 ile aynı JSON biçimini okur.

## Projeyi açmak

1. https://ai2.appinventor.mit.edu adresinde oturum açın.
2. **Projects → Import project (.aia) from my computer** ile `AkilliOtopark.aia` dosyasını seçin.
3. **Blocks** ekranında `FIREBASE` global değişkenindeki
   `https://PROJE-ADINIZ-default-rtdb.firebaseio.com` adresini kendi Firebase adresinizle değiştirin.
4. **Connect → AI Companion** ile telefonda deneyin ya da **Build → Android App (.apk)** ile kurun.

Gerçek Firebase adresi güvenlik nedeniyle bu dosyadan çıkarılmıştır.
