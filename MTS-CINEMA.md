# MTS Cinema

Latest: **v2.0.3**

Netflix-style original clean-room streaming app by MTS Smart Solution (own design/code, open/sample catalog — add your own legal content from Admin).

New in v2.0.3: **duration subscription codes** — 3, 6, 12, 24, 36, 48, 60, 72, 84 and 96 months (only each code's SHA-256 hash is in the app, plain codes are nowhere in the app/source). Redeeming a code starts the internal countdown from that moment; the Subscription page shows a **live countdown** (days/hours/minutes/seconds, updating every second), the redeem time and the expiry date. Expiry survives app restart and update, renewals stack on top of the current expiry, an expired plan downgrades with a Bengali message, and setting the phone clock back cannot extend the plan (max-seen clock guard).

Also: **Premium Lifetime subscription** support (secure lifetime code redeem — hash only) and the **⬆ Update button is always visible** at the top of Home (also in More, Settings and About). Tapping it really checks for a new version (GitHub Releases tag prefix `cinema-android-v`, falling back to `mts-cinema-version.json` in this repository), downloads the APK with progress, and opens the installer. The app also checks silently once a day and shows an update banner on Home when a newer version exists.

- Profiles add/edit/delete/PIN, Kids filtering
- Continue Watching with resume, Top 10, search + voice search
- Player seek/speed/fullscreen/progress, offline Downloads
- Admin add/edit/delete + JSON import/export for your own legal content
- Subscription trial/duration-code/Lifetime redeem with live countdown, age PIN, notifications, settings
- Visible in-app Update button (check → download → install)
- Installs over v2.0.2/v2.0.1/v2.0.0 keeping data; after that, updates come through the Update button

Download APK: https://drive.usercontent.google.com/download?id=1M0Cnr6e4Di6VC6wrJEAL9dfozY-AXcEi&export=download&confirm=t
All apps (Drive, MTS Releases): https://drive.google.com/drive/folders/1ojLzLtTVizD_ZSkkY7PrVkCQg4ack7La
Telegram: https://t.me/mtsctg

Developer: Md. Tipu Sultan, +8801828539177

If you trust MTS, You can feel Safe & Secure

- Facebook: www.fb.com/mrmtsctg/
- WhatsApp: www.wa.me/+8801828539177/
- YouTube: www.youtube.com/@mtsctg/
- Telegram: https://t.me/mtsctg
