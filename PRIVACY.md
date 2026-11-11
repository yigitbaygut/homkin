# Privacy / Gizlilik

_Last updated / Son güncelleme: 2026-10-07_

Homkin and its Roomies (Topsy, Framo, Copsy, Tikko, Pulso, Smilo, Glido, Kettlo, Sesly) have no accounts, no analytics, no ads and no tracking. **Nothing is ever sent to the developer.** Everything below happens on your Mac or directly between your Mac and the service named.

## What leaves your Mac

| When | What is sent | To |
|---|---|---|
| Homkin opens / you install or update a Roomie | A request for the Roomie list and the app download | GitHub (Pages and Releases) |
| Once a day while Homkin runs, or when you choose Check for Updates | A request for Homkin's update feed (the request names the Homkin and Sparkle versions; no system profile is sent) | GitHub (Pages and Releases) |
| Topsy › Weather is used | Your location (if you allow it) or the city you picked | Open-Meteo (weather data CC BY 4.0, place names from GeoNames) |
| Topsy › Lyrics is turned on | Title, artist, album and length of the playing song | LRCLIB |
| Topsy › Lyrics is turned on (at most every 12 hours) | Nothing; a small list of songs whose lyrics must not be shown is downloaded | GitHub (Pages) |
| You connect Topsy to Spotify (optional) | Search queries and playback commands, through **your own** Spotify developer app; sign-in happens on Spotify's page, your password is never seen | Spotify |

No other network requests are made. Pulso, Kettlo, Glido, Smilo, Copsy, Tikko and Framo never connect to the internet.

## What stays on your Mac

- **Files:** screenshots, recognized text, clipboard history and reminders in `~/Library/Application Support/Homkin/`. Copsy skips copies marked by password managers.
- **Settings:** `~/Library/Preferences/com.yigitbaygut.*`.
- **Spotify session key:** your Mac's Keychain. "Disconnect" deletes it together with everything that came from Spotify (including your playlist order).
- **Notes (Scribbo):** stay in Apple Notes.
- **Messages in Topsy (optional, off by default):** WhatsApp / Messages notifications are read from macOS's own notification database on this Mac (needs Full Disk Access). Nothing is stored or sent; when the option is off the database is not opened.
- **Claude activity in Topsy (optional, off by default):** read from local Claude Code session files. Hooks are added to `~/.claude/settings.json` only when you press Connect (a backup is made) and only ours are removed.
- **Text recognition (Framo):** done on-device with Apple's Vision framework.

## Permissions

Each Roomie asks macOS for only what it needs, and you can revoke any of them in System Settings › Privacy & Security:
Topsy — Automation (Spotify, Notes), Location (optional), Accessibility (optional: volume / brightness keys), Full Disk Access (optional: messages); Framo — Screen Recording; Copsy, Smilo, Glido — Accessibility; Sesly — System Audio Recording (audio is processed live and never recorded or saved).

## Deleting your data

Remove a Roomie from Homkin (moves it to the Trash), then delete `~/Library/Application Support/Homkin/` and `~/Library/Preferences/com.yigitbaygut.*.plist`. Disconnect Spotify first to delete the Keychain item.

## Contact

Questions: open an issue in this repository.

---

## Türkçe

Homkin ve roomie'lerinde hesap, analitik, reklam ve takip yoktur. **Geliştiriciye hiçbir veri gitmez.**

- **Mac'ten çıkanlar:** Homkin roomie listesini ve indirdiğin roomie'yi GitHub'dan alır; açıkken günde bir kendi güncellemesine bakar (istekte sadece Homkin ve Sparkle'ın sürümü yazar, sistem bilgisi gönderilmez). Topsy'nin Hava Durumu'nda konumun (izin verirsen) ya da seçtiğin şehir Open-Meteo'ya gider. Şarkı sözleri açıksa çalan şarkının adı, sanatçısı, albümü ve süresi LRCLIB'e gider. Sözler açıkken en çok 12 saatte bir GitHub'dan sözleri gösterilmeyecek şarkıların küçük listesi indirilir (hiçbir şey gönderilmez). Spotify'a bağlanırsan arama ve çalma istekleri **kendi** Spotify geliştirici uygulaman üzerinden Spotify'a gider; giriş Spotify'ın sayfasında yapılır. Başka hiçbir istek yapılmaz. Pulso, Kettlo, Glido, Smilo, Copsy, Tikko ve Framo internete hiç bağlanmaz.
- **Mac'te kalanlar:** ekran görüntüleri, okunan metinler, pano geçmişi ve hatırlatmalar `~/Library/Application Support/Homkin/`'de; ayarlar `~/Library/Preferences/com.yigitbaygut.*`'da; Spotify oturum anahtarı Anahtar Zinciri'nde ("Bağlantıyı Kes" anahtarı ve Spotify'dan gelen her şeyi siler); notlar Apple Notlar'da. Mesaj bildirimleri (isteğe bağlı, varsayılan kapalı) bu Mac'teki sistem kaydından okunur, saklanmaz ve gönderilmez. Claude etkinliği (isteğe bağlı, varsayılan kapalı) yerel Claude Code dosyalarından okunur. Metin tanıma Apple'ın Vision'ı ile cihazda yapılır.
- **İzinler:** her roomie sadece ihtiyacı olanı ister; hepsi Sistem Ayarları › Gizlilik ve Güvenlik'ten geri alınabilir. Sesly sesi anlık işler, hiçbir zaman kaydetmez.
- **Silmek için:** roomie'yi Homkin'den kaldır, sonra `~/Library/Application Support/Homkin/` ve `~/Library/Preferences/com.yigitbaygut.*.plist` dosyalarını sil. Önce Spotify bağlantısını kes.
