# StopSpeak — Silent Check-in TEST Prototype

**This is a test prototype, not the live app.** It tests the silent / stealth
safe-mark ideas for StopSpeak (a hands-free Indiana traffic-stop aid) before
anything is built into the real app.

**Nothing here is real.** No Firebase, no sign-in, no network calls from the
page itself (it loads Leaflet map tiles from OpenStreetMap and the Leaflet
library from unpkg), no real messages, no real alerts. Every "contact" is
simulated on the page only, and every message shown is labelled TEST.

Live test page (GitHub Pages): https://kmberry1989.github.io/stopspeak-silent-checkin-test/

## What it tests

- **Silent / stealth check-in** — no prompt, no banner, no sound, no vibration;
  the driver just knows to check in within a window (5/15/30 min, default 15).
- **Bank-robbery silent button** — a hidden on-screen button only the driver knows.
- **Safe word / duress word** — duress shows the identical "marked safe" screen;
  only the simulated contacts panel and the test log show the duress alert.
- **Duress PIN, Android lock-screen pattern, tap gesture** (triple-tap stand-in
  for double-blink), **security question**, **photo / thumbs-up** check-in.
- **Shareable stop information** — pre-selected ahead of time, never forced:
  Stop Score, reason for stop, duration, date/time, location, route, top speed,
  recording (whether one exists — the file itself is never auto-sent), silence
  count, early-stop watch, officer name/badge, outcome, battery level. Per-contact
  toggles, with a preview of exactly what each contact would receive.
- **Trip / arrival check-in** — home address, destination, ETA + grace period;
  no arrival by ETA + grace = a "not confirmed arrived" heads-up, never a danger
  claim; a late arrival clears it.
- **Map** — Leaflet + OpenStreetMap, TEST simulated locations only around Kokomo,
  IN. Route polyline, stop pins (time ended, duration, status), last known
  location, home and destination pins with the planned route and ETA. Duress is
  never labelled differently on the map itself.
- **Signal loss** — freezes the last known location honestly ("last known — no new
  location since [time]"), dashed route line after it, server timer keeps running.
- **Battery level** — read with `navigator.getBattery` where supported (Android
  Chrome); iOS Safari does not expose it and the page says so honestly. Logged at
  stop start/end and every check-in. At 10% or lower the page suggests a 5-minute
  window and prioritises the log + last known location. Simulated battery slider
  (TEST) and a dead-zone warning toggle included. **Battery triggers (both in,
  switchable):** automatic opt-in trigger — fires once when the battery hits the
  low threshold (default 10%, adjustable 5/10/15/20%) or when the dead-zone toggle
  is turned on, logging last known location + battery and showing the simulated
  contacts message; and a big manual "Low battery — send my last location" button
  the driver can tap any time. Both are logged.

## Rules the test follows

- A duress check-in looks identical to a real safe mark on the phone.
- A later safe mark **cannot** cancel a duress alarm — only the contacts, after a
  voice/video check, can stand it down.
- A missed silent check-in leads only to a "not confirmed safe" heads-up — never a
  claim of danger.
- Fingerprint / Face ID are not offered as a safe confirmation — they prove
  presence, not freedom, and can be forced.

## The live app

The real StopSpeak prototype lives at https://github.com/Kmberry1989/stopspeak
and https://stopspeak.netlify.app/ — this test repo is separate and changes
nothing there.
