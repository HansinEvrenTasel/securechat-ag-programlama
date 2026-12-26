# SecureChat: Uçtan Uca Şifreli Mesajlaşma Uygulaması

BSM 451 Ağ Programlama / Dönem Projesi

<p>
  <img src="docs/screenshots/acik-sohbetler.png" width="200" alt="Sohbet listesi, açık tema">
  <img src="docs/screenshots/acik-grup-sohbeti.png" width="200" alt="Grup sohbeti, açık tema">
  <img src="docs/screenshots/koyu-birebir-sohbet.png" width="200" alt="Birebir sohbet, koyu tema">
</p>

## Projenin Amacı

Soket programlama ile, mesajların yalnızca gönderen ve alıcı tarafından okunabildiği **sertifika tabanlı bir mesajlaşma sistemi** geliştirmek. Mesajlar telefonda şifrelenir; sunucu yalnızca şifreli veriyi iletir, içeriği hiçbir zaman göremez.

## Özellikler

- **Birebir, grup ve yayın mesajları:** Kalıcı TCP bağlantısı üzerinden gerçek zamanlı iletim.
- **Uçtan uca şifreleme:** Mesaj AES-256-GCM ile bir kez şifrelenir, anahtar her alıcı için RSA-OAEP ile sarılır, mesaj RSA-PSS ile imzalanır.
- **Sertifika altyapısı:** Her sunucunun kendi sertifika otoritesi (CA) vardır. Uygulama anahtar çiftini cihazda üretir, CSR ile X.509 sertifikası alır ve karşılıklı TLS (mTLS) ile giriş yapar.
- **Asgari veri saklama:** Tüm alıcılar mesajı aldığında şifreli içerik silinir, veritabanında yalnızca SHA-256 özeti ve üst veriler kalır.
- **Çevrimdışı iletim:** Mesajlar sunucuda bekler ve alıcının sonraki girişinde iletilir.
- **Android uygulaması:** Aynı anda birden fazla sunucu, Türkçe ve İngilizce arayüz, açık ve koyu tema.

## Kullanılan Teknolojiler

| Alan | Teknoloji | Projedeki kullanımı |
|---|---|---|
| Sunucu | C#, .NET 10 | TCP sunucusu, oturumlar, mesaj yönlendirme, CA |
| Mobil istemci | Flutter, Dart | Android uygulaması |
| Durum yönetimi | Riverpod | Mobil uygulama |
| Veritabanı | PostgreSQL 17, Entity Framework Core | Kullanıcılar, gruplar, mesaj kayıtları |
| Yerel depolama | SQLite, Android güvenli depolama | Sohbet geçmişi ve özel anahtar |
| Ağ | TCP soketleri, TLS 1.2/1.3 (mTLS) | Güvenli taşıma katmanı |
| Kriptografi | AES-256-GCM, RSA-OAEP, RSA-PSS, SHA-256, PBKDF2, X.509 | Şifreleme, imza, parola ve sertifikalar |
| Dağıtım | Docker, Docker Compose | Sunucu ve veritabanının çalıştırılması |
| Tasarım | PlantUML | UML diyagramları |

## Mimari

```
 Android (Flutter)                     Sunucu (C# / .NET 10)               PostgreSQL
 ┌──────────────────────┐   TCP +      ┌─────────────────────────┐        ┌──────────────┐
 │ şifreler, imzalar,   │   mTLS       │ CA, oturumlar, iletim,  │  EF    │ kullanıcılar,│
 │ çözer; özel anahtar  │◄────────────►│ imza denetimi; yalnızca │◄──────►│ gruplar,     │
 │ cihazda kalır        │ [boy][JSON]  │ şifreli veriyi görür    │  Core  │ mesajlar     │
 └──────────────────────┘              └─────────────────────────┘        └──────────────┘
```

Her paket, 4 baytlık uzunluk bilgisi ve ardından gelen JSON gövdesinden oluşur. Tasarımın ayrıntıları ve UML diyagramları [docs/](docs/README.md) klasöründedir.

## Klasörler

| Klasör | İçerik |
|---|---|
| [server/](server/README.md) | C# sunucusu, ortak protokol kütüphanesi, entegrasyon testleri, başarım ölçüm programı, Docker dosyaları |
| [mobile/](mobile/README.md) | Flutter Android istemcisi |
| [docs/](docs/README.md) | UML diyagramları, ekran görüntüleri ve ölçüm sonuçları |

Alt klasörlerdeki belgeler İngilizcedir.

## Çalıştırma

**Gerekenler:** Docker, Flutter 3.47 veya üstü, Android SDK ve bir emülatör ya da telefon.

1. `server/.env` dosyasını oluşturup uygulamanın bağlanacağı adresi yazın. Android emülatörü için:

   ```sh
   SERVER_HOST=10.0.2.2
   ```

   Aynı Wi-Fi ağındaki bir telefon için bilgisayarın yerel IP adresini yazın. Sunucu internete açılacaksa `POSTGRES_PASSWORD` ile güçlü bir parola da belirleyin.

2. Sunucuyu ve veritabanını başlatın, ardından sunucu dosyasını alın:

   ```sh
   cd server
   docker compose up -d --build
   docker compose cp chat:/app/data/securechat-server.json .
   ```

3. `securechat-server.json` dosyasını telefona kopyalayın ve uygulamayı çalıştırın:

   ```sh
   cd ../mobile
   flutter pub get
   flutter run
   ```

4. Uygulamada sol üstteki menü düğmesiyle sunucu çubuğunu açın, **+** düğmesine basın, dosyadan içe aktarma seçeneğiyle `securechat-server.json` dosyasını seçip kaydedin.

Docker'sız kurulum, gerçek sunucuya dağıtım ve tüm ayarlar için [server/README.md](server/README.md) ve [mobile/README.md](mobile/README.md) dosyalarına bakın.

## Testler ve Ölçümler

```sh
cd server && docker compose up -d db && dotnet test     # gerçek TLS soketleri üzerinde 32 entegrasyon testi
cd mobile && flutter test                               # 32 istemci birim testi
```

Aynı makinede (loopback, i7-13650HX) alınan sonuçlar:

| Ölçüm | Sonuç |
|---|---|
| Birebir mesaj, şifrelemeden alıcıda çözülmesine kadar | medyan 9,1 ms, p99 18,3 ms |
| Sunucu iş hacmi | yaklaşık 1.300 mesaj/sn |
| 256 kullanıcıya yayın mesajı | yaklaşık 120 KB'lık tek çerçeve |
| 1.000 bekleyen mesajın çevrimdışı kullanıcıya iletilmesi | 0,72 sn, kayıp yok |

Tüm ölçümler: [docs/olcum-sonuclari.md](docs/olcum-sonuclari.md)

## Sınırlar

- Bir sunucu en fazla 256 kayıtlı kullanıcı destekler.
- Bir hesap aynı anda tek cihazda açık olabilir; sohbet geçmişi yeni cihaza taşınmaz.
- Okundu bilgisi, yazıyor göstergesi ve medya gönderimi yoktur.

## Projeyi Geliştirenler

| Geliştirici | Alan |
|---|---|
| Ayhan Dalkıran | Sunucu |
| Ömer Faruk Türkdoğdu | Mobil istemci |
| Hansın Evren Taşel | Paket yapısı ve protokol |

## Lisans

[MIT](LICENSE)
