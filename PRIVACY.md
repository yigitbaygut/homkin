# Privacy / Gizlilik

_Last updated / Son güncelleme: 2026-12-14_

Homkin and its Roomies (Topsy, Framo, Copsy, Datey, Pulso, Smilo, Glido, Kettlo, Sesly, Scribbo, Sebastian, Snappo, Cuey, Mopsy, Peeko) have no accounts, no analytics, no ads and no tracking. **Nothing is ever sent to the developer.** Everything below happens on your Mac or directly between your Mac and the service named.

## What leaves your Mac

| When | What is sent | To |
|---|---|---|
| Homkin opens / you install or update a Roomie | A request for the Roomie list and the app download | GitHub (Pages and Releases) |
| Once a day while Homkin runs, or when you choose Check for Updates | A request for Homkin's update feed (the request names the Homkin and Sparkle versions; no system profile is sent) | GitHub (Pages and Releases) |
| Topsy › Weather is used | Your location (if you allow it) or the city you picked | Open-Meteo (weather data CC BY 4.0, place names from GeoNames) |
| Topsy › Lyrics is turned on | Title, artist, album and length of the playing song | LRCLIB |
| Topsy › Full screen › Artist tab is opened | Name of the playing song's artist (once per artist; kept in memory, not on disk) | Apple's public catalog search (itunes.apple.com); album covers are loaded from Apple |
| Topsy › Lyrics is turned on (at most every 12 hours) | Nothing; a small list of songs whose lyrics must not be shown is downloaded | GitHub (Pages) |
| Scribbo › you clip a web page (Share menu, Sebastian's `clip`, or a pasted link) | A request for that page and its preview image, to show it as a link card in your note | The site you clipped |
| Sebastian › you convert a currency | A request for the daily reference rates (nothing about you is sent) | European Central Bank |
| You connect Topsy to Spotify (optional) | Search queries and playback commands, through **your own** Spotify developer app; sign-in happens on Spotify's page, your password is never seen | Spotify |

No other network requests are made. Pulso, Kettlo, Glido, Smilo, Copsy, Datey, Framo, Snappo, Cuey, Mopsy, Peeko and Sesly never connect to the internet.

## What stays on your Mac

- **Files:** screenshots, recognized text, clipboard history and reminders in `~/Library/Application Support/Homkin/`. Copsy skips copies marked by password managers.
- **Settings:** `~/Library/Preferences/com.yigitbaygut.*`.
- **Spotify session key:** your Mac's Keychain. "Disconnect" deletes it together with everything that came from Spotify (including your playlist order).
- **Notes (Scribbo):** plain Markdown files on this Mac, in `~/Library/Application Support/Homkin/Scribbo/Notlar/`. Locked notes are encrypted; the key stays in your Keychain.
- **Messages in Topsy (optional, off by default):** WhatsApp / Messages notifications are read from macOS's own notification database on this Mac (needs Full Disk Access). Nothing is stored or sent; when the option is off the database is not opened.
- **Claude activity in Topsy (optional, off by default):** read from local Claude Code session files. Hooks are added to `~/.claude/settings.json` only when you press Connect (a backup is made) and only ours are removed.
- **Text recognition (Framo):** done on-device with Apple's Vision framework.

## Permissions

Each Roomie asks macOS for only what it needs, and you can revoke any of them in System Settings › Privacy & Security:
Topsy — Automation (Spotify, Notes), Location (optional), Accessibility (optional: volume / brightness keys), Full Disk Access (optional: messages); Framo — Screen Recording; Copsy, Smilo, Glido — Accessibility; Sesly — System Audio Recording (audio is processed live and never recorded or saved).

## Deleting your data

Remove a Roomie from Homkin (moves it to the Trash), then delete `~/Library/Application Support/Homkin/` and `~/Library/Preferences/com.yigitbaygut.*.plist`. Disconnect Spotify first to delete the Keychain item.

## Contact form

When you write through the form at homkin.com/iletisim, your name (optional), email address, topic, app and message are sent to the developer by email, only so the developer can reply. There is no database: the message stays in the developer's mailbox. To limit abuse, the server keeps a salted hash of your IP address (never the address itself) for at most 2 days. If you want your message deleted, say so through the form or in a reply to the developer's email.

## Contact

Questions: use the contact form at homkin.com/iletisim.

---

## Türkçe

Homkin ve roomie'lerinde hesap, analitik, reklam ve takip yoktur. **Geliştiriciye hiçbir veri gitmez.**

- **Mac'ten çıkanlar:** Homkin roomie listesini ve indirdiğin roomie'yi GitHub'dan alır; açıkken günde bir kendi güncellemesine bakar (istekte sadece Homkin ve Sparkle'ın sürümü yazar, sistem bilgisi gönderilmez). Topsy'nin Hava Durumu'nda konumun (izin verirsen) ya da seçtiğin şehir Open-Meteo'ya gider. Şarkı sözleri açıksa çalan şarkının adı, sanatçısı, albümü ve süresi LRCLIB'e gider. Scribbo'da bir web sayfasını kırparsan o sayfa ve önizleme resmi, notundaki bağlantı kartı için o siteden indirilir. Sebastian'da kur çevirirsen günlük kurlar Avrupa Merkez Bankası'ndan alınır (senden bir şey gönderilmez). Topsy'nin tam ekranında Sanatçı sekmesini açarsan çalan şarkının sanatçı adı Apple'ın açık katalog aramasına gider (kapaklar da Apple'dan gelir). Sözler açıkken en çok 12 saatte bir GitHub'dan sözleri gösterilmeyecek şarkıların küçük listesi indirilir (hiçbir şey gönderilmez). Spotify'a bağlanırsan arama ve çalma istekleri **kendi** Spotify geliştirici uygulaman üzerinden Spotify'a gider; giriş Spotify'ın sayfasında yapılır. Başka hiçbir istek yapılmaz. Pulso, Kettlo, Glido, Smilo, Copsy, Datey, Framo, Snappo, Cuey, Mopsy, Peeko ve Sesly internete hiç bağlanmaz.
- **Mac'te kalanlar:** ekran görüntüleri, okunan metinler, pano geçmişi ve hatırlatmalar `~/Library/Application Support/Homkin/`'de; ayarlar `~/Library/Preferences/com.yigitbaygut.*`'da; Spotify oturum anahtarı Anahtar Zinciri'nde ("Bağlantıyı Kes" anahtarı ve Spotify'dan gelen her şeyi siler); Scribbo'nun notları bu Mac'te düz Markdown dosyaları olarak `~/Library/Application Support/Homkin/Scribbo/Notlar/`'da (kilitli notlar şifreli, anahtar Anahtar Zinciri'nde). Mesaj bildirimleri (isteğe bağlı, varsayılan kapalı) bu Mac'teki sistem kaydından okunur, saklanmaz ve gönderilmez. Claude etkinliği (isteğe bağlı, varsayılan kapalı) yerel Claude Code dosyalarından okunur. Metin tanıma Apple'ın Vision'ı ile cihazda yapılır.
- **İzinler:** her roomie sadece ihtiyacı olanı ister; hepsi Sistem Ayarları › Gizlilik ve Güvenlik'ten geri alınabilir. Sesly sesi anlık işler, hiçbir zaman kaydetmez.
- **Silmek için:** roomie'yi Homkin'den kaldır, sonra `~/Library/Application Support/Homkin/` ve `~/Library/Preferences/com.yigitbaygut.*.plist` dosyalarını sil. Önce Spotify bağlantısını kes.

### İletişim formu

homkin.com/iletisim'deki formdan yazdığında adın (isteğe bağlı), e-posta adresin, konu, uygulama ve mesajın geliştiriciye e-postayla gelir; sadece sana cevap vermek için kullanılır. Veritabanı yok, mesaj geliştiricinin posta kutusunda durur. Kötüye kullanımı sınırlamak için sunucu IP adresinin kendisini değil, tuzlu özetini (geri çevrilemeyen bir karma) en çok 2 gün tutar. Mesajının silinmesini istersen formdan ya da gelen cevaba yazman yeterli.
