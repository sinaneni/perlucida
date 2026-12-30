<img src="icon.png" alt="" width="96">

# Perlucida

A glass dock, a slim top bar and flowing window animations for Windows 11, in the manner of macOS.

**[Download the latest version](../../releases/latest)** (`Perlucida-Setup.exe`, Windows 11, 64-bit, free)

*Türkçe açıklama [aşağıda](#türkçe).*

## What it does

- **Dock** with your pinned and open apps, live window previews, progress and unread badges, Downloads and the recycle bin.
- **Window animation**: windows flow into their icon in the dock when they are minimized, and back out of it.
- **Top bar** with the menu of the app in front, processor, graphics, memory and network load, battery, Wi-Fi and the clock.
- **Search** on the Windows key: apps, files, settings, sums and conversions.
- **Control centre and notification centre** in clear, refracting glass.
- **Alt+Tab** as a glass panel with live pictures of your windows.
- **Apps window** with all your programs in groups.
- **Settings** for size, glass, speed of the animations, and what is shown. English and Turkish.

While it runs, the Windows taskbar is hidden. When you quit Perlucida, Windows works as before.

## Good to know

- This is version 0.1, an early one.
- The installer is not signed yet, so Windows SmartScreen may warn about an unknown publisher. The SHA-256 of the file stands beside it on the release page:

  ```powershell
  Get-FileHash .\Perlucida-Setup.exe -Algorithm SHA256
  ```
- It installs for your account only, and does not ask for administrator rights. Remove it like any other app, in the Windows settings.
- No account, no advertising, no usage tracking. After it starts, and then once a day, it asks GitHub whether there is a newer version; you can switch that off.

The source code is not public. The terms are in [LICENSE.txt](LICENSE.txt), the notices of the open source parts it is built with in [THIRD-PARTY.txt](THIRD-PARTY.txt).

Found a fault, or missing something? [Open an issue](../../issues).

## Türkçe

Perlucida, Windows 11'e macOS tarzında cam bir dock, ince bir üst çubuk ve akıcı pencere animasyonları getirir. Arama, denetim merkezi, bildirim merkezi, Alt+Tab ve uygulamalar penceresi de içindedir.

[Son sürümü indir](../../releases/latest), `Perlucida-Setup.exe` dosyasını çalıştır. Arayüz İngilizce başlar, ayarlardan Türkçe seçilir. Kurulum dosyası henüz imzalı olmadığı için Windows bilinmeyen yayıncı uyarısı gösterebilir.

---

Perlucida is an independent project by Sina Neni. It has no connection with Microsoft or Apple. Windows and macOS are trademarks of their owners.
