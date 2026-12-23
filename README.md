# Strategos Bot — Travian bot for private servers (Android + Windows host)

Public downloads for the **Windows host** of Strategos Bot: it keeps your accounts running around
the clock on a PC, so your phone does not have to stay awake for it.

**→ [strategosbot.win](https://strategosbot.win)** · [Download](https://strategosbot.win/download/) · [Scarica (IT)](https://strategosbot.win/it/download/)

---

## What this is

Strategos Bot is an automation app for **private Travian servers**: auto builder (build queues), auto
farm lists, auto evade, hero handling, trade routes and multi-account switching, with a free plan and
a 30-day Pro trial, no card required.

It runs in two places, and they work together:

| | Where it runs | What it is for |
|---|---|---|
| **Android app** | Your phone | Full bot + control panel. Up to 5 accounts. Android 8.0+ |
| **Windows host** *(this repo)* | Your PC | Keeps accounts running 24/7 without draining the phone. You still drive it from the Android app |

The PC host needs **no Java**, installs **without administrator rights**, and works on Windows
10 and 11.

## Download

**[⬇ StrategosBot-Setup.exe — latest release](https://github.com/strategosbot-dev/strategos-pc/releases/latest/download/StrategosBot-Setup.exe)**

Verify what you downloaded before running it:

```powershell
Get-FileHash .\StrategosBot-Setup.exe -Algorithm SHA256
```

The fingerprint published on the download page must match, character for character:
<https://strategosbot.win/download/>

### "Windows protected your PC"

The installer is not code-signed yet, so **SmartScreen shows that warning for any new app**. It
is not a verdict about the file — it means Windows has not seen this signature often enough yet.
Click **More info**, then **Run anyway**. Checking the SHA-256 above is the real verification, and
it is stronger than a signature prompt.

## Where the source is

This repository hosts **release binaries only**. The application source is private.
Issues and questions are handled on Discord, linked from the site.

## Links

- Website — <https://strategosbot.win>
- What it automates — <https://strategosbot.win/travian-private-server-automation>
- Features guide — <https://strategosbot.win/features-guide>
- Running it 24/7 on a PC — <https://strategosbot.win/pc-guide>
- FAQ — <https://strategosbot.win/faq>
- Italiano — <https://strategosbot.win/it/>

## Trademarks

Strategos Bot is an independent project. It is not affiliated with, endorsed by, or connected to
any game publisher, and it is built for **private servers**. All trademarks belong to their
respective owners.
