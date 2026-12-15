# Privacy / Gizlilik

_Last updated / Son güncelleme: 2026-12-15_

Homkin and its Roomies (Topsy, Framo, Copsy, Datey, Vitty, Grinny, Glido, Kettlo, Sesly, Scribbo, Sebastian, Snappo, Cuey, Mopsy, Peeko) have no accounts, no analytics, no crash reports, no ads and no tracking. **The apps never send anything to the developer and collect no personal data.** Everything below happens on your Mac or directly between your Mac and the service named. Like any web server, those services see your IP address. The only thing you can send to the developer is a message through the contact form (see below).

## What leaves your Mac

| When | What is sent | To |
|---|---|---|
| Homkin opens / you install or update a Roomie | A request for the Roomie list and the Roomie's download | GitHub (Releases) |
| Once a day while Homkin runs, or when you choose Check for Updates | A request for Homkin's own update (the request names the Homkin and Sparkle versions; no system profile is sent) | GitHub (Releases) |
| You start a speed test (Vitty, Sebastian) | Measurement traffic from macOS's own `networkQuality` tool, only while the test runs | Apple's measurement servers |
| You add a translation language (Topsy, Sebastian) | A request for the language pack; translating itself happens on your Mac | Apple |
| Sebastian › you convert a currency | A request for the daily reference rates (nothing about you is sent) | European Central Bank |
| Scribbo › you clip a web page (Share menu, Sebastian's `clip`, or a pasted link) | A request for that page and its preview image, to show it as a link card in your note | The site you clipped |
| Topsy shows the cover of a Spotify song | A request for the cover image | Spotify's cover server |
| Topsy › Lyrics is turned on (off by default) | Title, artist, album and length of the playing song | LRCLIB (a community lyrics database) |
| Topsy › Lyrics is turned on (at most every 12 hours) | Nothing; a small list of songs whose lyrics must not be shown is downloaded | GitHub (Releases) |

No other network requests are made. Copsy, Datey, Grinny, Glido, Kettlo, Sesly, Mopsy, Cuey, Peeko, Snappo and Framo never connect to the internet; Vitty only does during a speed test.

Topsy reads the playing song from the Spotify and Music apps on your Mac (through macOS Automation, without going online). There is no Spotify sign-in and nothing is stored by Spotify through Homkin.

## What stays on your Mac

- **Files:** screenshots, recognized text, clipboard history and reminders in `~/Library/Application Support/Homkin/`. Copsy skips copies marked by password managers.
- **Settings:** `~/Library/Preferences/com.yigitbaygut.*`.
- **Notes (Scribbo):** plain Markdown files on this Mac, in `~/Library/Application Support/Homkin/Scribbo/Notlar/`. Locked notes are encrypted; the key stays in your Keychain.
- **Messages in Topsy (optional, off by default):** WhatsApp / Messages notifications are read from macOS's own notification database on this Mac (needs Full Disk Access). Nothing is stored or sent; when the option is off the database is not opened.
- **Claude Code activity in Topsy (optional, off by default):** read from local Claude Code session files. Hooks are added to `~/.claude/settings.json` only when you press Connect (a backup is made) and only ours are removed.
- **Text recognition (Framo):** done on-device with Apple's Vision framework.

## Permissions

Each Roomie asks macOS for only what it needs, and you can revoke any of them in System Settings › Privacy & Security:
Topsy — Automation (Spotify, Music, Notes), Accessibility (optional: volume / brightness keys), Full Disk Access (optional: messages); Framo — Screen Recording; Copsy, Grinny, Glido — Accessibility; Sesly — System Audio Recording (audio is processed live and never recorded or saved).

## Deleting your data

Remove a Roomie from Homkin (moves it to the Trash), then delete `~/Library/Application Support/Homkin/` and `~/Library/Preferences/com.yigitbaygut.*.plist`. The key of locked notes stays in your Keychain until you delete it there.

## Contact form and personal data (KVKK)

The apps collect no personal data. The only personal data the developer receives is what you type into the contact form at homkin.com/iletisim.

- **Controller:** Yiğit Baygut, developer of Homkin. Contact: homkin.com/iletisim.
- **Data:** name (optional), email address, topic, app and message. To limit abuse, the server keeps a salted hash of your IP address (never the address itself) for at most 2 days. The hosting provider also keeps standard access logs (IP address, date, requested page) for security, for the period it sets.
- **Purpose and legal basis:** to reply to you and to prevent abuse. Based on your request before a contract is made and on the developer's legitimate interest (Turkish Law No. 6698 [KVKK], art. 5/2).
- **Retention:** a message is kept in the developer's mailbox for at most 1 year after it is answered, or deleted right away if you ask.
- **Sharing:** the email and hosting service providers that carry your message. Their servers may be outside Türkiye.
- **Your rights (KVKK art. 11):** to ask whether your data is processed and get information, to ask for correction or deletion, to object, and to claim compensation for damage. Use the contact form; you get an answer within 30 days.
- The site has no cookies and no analytics.

## Contact

Questions: use the contact form at homkin.com/iletisim.

---

## Türkçe

Homkin ve roomie'lerinde hesap, analitik, çökme raporu, reklam ve takip yoktur. **Uygulamalar geliştiriciye hiçbir veri göndermez, kişisel veri toplamaz.** Aşağıdakilerin hepsi Mac'inde ya da Mac'inle adı geçen hizmet arasında olur. O hizmetler, her web sunucusu gibi IP adresini görür. Geliştiriciye gidebilecek tek şey iletişim formundan yazdığın mesajdır (aşağıda).

### Mac'ten çıkanlar

- **Homkin:** açılınca roomie listesini, bir roomie'yi indirirken ya da güncellerken onun dosyasını GitHub'dan alır. Açıkken günde bir kendi güncellemesine bakar (istekte sadece Homkin ve Sparkle'ın sürümü yazar, sistem bilgisi gönderilmez).
- **Hız testi (Vitty ve Sebastian):** sen başlatınca macOS'un kendi `networkQuality` aracı Apple'ın ölçüm sunucularına ölçüm trafiği gönderir. Test bitince başka istek olmaz.
- **Çeviri (Topsy ve Sebastian):** bir dil eklersen dil paketi Apple'dan iner. Çeviri Mac'inde yapılır.
- **Kur (Sebastian):** kur çevirirsen günlük kurlar Avrupa Merkez Bankası'ndan alınır. Senden bir şey gönderilmez.
- **Scribbo:** bir web sayfasını kırparsan ya da bağlantı yapıştırırsan o sayfa ve önizleme resmi, notundaki bağlantı kartı için o siteden indirilir.
- **Çalan şarkı (Topsy):** Spotify ve Müzik uygulamasından Mac'inde okunur, internete çıkmaz. Spotify şarkılarının kapak resmi Spotify'ın kapak sunucusundan gelir. Spotify girişi yok.
- **Şarkı sözleri (Topsy):** varsayılan kapalı. Açarsan çalan şarkının adı, sanatçısı, albümü ve süresi LRCLIB'e (topluluk söz veritabanı) gider. Sözler açıkken en çok 12 saatte bir GitHub'dan, sözleri gösterilmeyecek şarkıların küçük listesi indirilir. Hiçbir şey gönderilmez.
- **Başka istek yapılmaz.** Copsy, Datey, Grinny, Glido, Kettlo, Sesly, Mopsy, Cuey, Peeko, Snappo ve Framo internete hiç bağlanmaz; Vitty sadece hız testinde bağlanır.

### Mac'te kalanlar

- Ekran görüntüleri, okunan metinler, pano geçmişi ve hatırlatmalar `~/Library/Application Support/Homkin/`'de. Copsy, şifre yöneticilerinin işaretlediği kopyaları atlar.
- Ayarlar `~/Library/Preferences/com.yigitbaygut.*`'da.
- Scribbo'nun notları bu Mac'te düz Markdown dosyaları olarak `~/Library/Application Support/Homkin/Scribbo/Notlar/`'da. Kilitli notlar şifreli, anahtar Anahtar Zinciri'nde.
- Mesaj bildirimleri (isteğe bağlı, varsayılan kapalı) bu Mac'teki sistem kaydından okunur, saklanmaz ve gönderilmez.
- Claude Code etkinliği (isteğe bağlı, varsayılan kapalı) yerel Claude Code dosyalarından okunur.
- Metin tanıma (Framo) Apple'ın Vision'ı ile Mac'inde yapılır.

### İzinler

Her roomie sadece ihtiyacı olanı ister; hepsi Sistem Ayarları › Gizlilik ve Güvenlik'ten geri alınabilir. Sesly sesi anlık işler, hiçbir zaman kaydetmez.

### Silmek için

Roomie'yi Homkin'den kaldır, sonra `~/Library/Application Support/Homkin/` ve `~/Library/Preferences/com.yigitbaygut.*.plist` dosyalarını sil. Kilitli notların anahtarı, sen silene kadar Anahtar Zinciri'nde kalır.

### Kişisel verilerin korunması (KVKK)

Uygulamalar kişisel veri toplamaz. Geliştiricinin aldığı tek kişisel veri, homkin.com/iletisim'deki forma yazdıklarındır. Sitede çerez ve analitik yok.

- **Veri sorumlusu:** Yiğit Baygut (Homkin'in geliştiricisi). İletişim: homkin.com/iletisim.
- **İşlenen veri:** adın (isteğe bağlı), e-posta adresin, konu, uygulama ve mesajın. Kötüye kullanımı sınırlamak için sunucu IP adresinin kendisini değil, tuzlu özetini (geri çevrilemeyen bir karma) en çok 2 gün tutar. Barındırma sağlayıcısı da güvenlik için standart erişim kayıtlarını (IP adresi, tarih, istenen sayfa) kendi belirlediği süre boyunca tutar.
- **Amaç:** sana cevap vermek ve kötüye kullanımı önlemek.
- **Hukuki sebep:** talebin üzerine sözleşme öncesi işlemler ve geliştiricinin meşru menfaati (6698 sayılı KVKK m. 5/2).
- **Saklama süresi:** mesaj cevaplandıktan sonra en çok 1 yıl geliştiricinin posta kutusunda durur. İstersen hemen silinir.
- **Aktarım:** mesajını taşıyan e-posta ve barındırma hizmeti sağlayıcılarına. Sunucuları yurt dışında olabilir.
- **Haklarınız (KVKK m. 11):** verinin işlenip işlenmediğini ve bilgi isteme, düzeltme ve silme isteme, işlemeye itiraz etme, zararın giderilmesini isteme. Başvuru için iletişim formunu kullan; 30 gün içinde cevap verilir.

### İletişim formu

Forma yazdığında mesajın geliştiriciye e-postayla gelir ve sadece sana cevap vermek için kullanılır. Veritabanı yok, mesaj geliştiricinin posta kutusunda durur. Mesajının silinmesini istersen formdan ya da gelen cevaba yazman yeterli. Ayrıntılar yukarıdaki KVKK bölümünde.
