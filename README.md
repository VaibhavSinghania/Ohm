# Ohm

**Battery care for Mac laptops.** Ohm sits in your menu bar and warns you before your battery takes damage.

<p align="center">
  <img src="images/welcome.png" alt="Ohm's welcome window: Battery care, on autopilot" width="420">
</p>

- **Low battery alerts** at 20%, 15%, 10% and 5%
- **Overcharge reminders** when you stay plugged in at 100%
- **Heat warnings** when your battery runs hot
- **Battery health** and time left, one click away

Free. No internet connection, no tracking, no account.

## Download

1. Download **Ohm-1.0.zip** from the [latest release](../../releases/latest).
2. Follow the [install guide](INSTALL.md). It takes about two minutes.

Works on Mac laptops with macOS 13 Ventura or later, on Apple Silicon and Intel.

> **Heads up:** Ohm isn't registered with Apple's paid developer program, so the first time you open it macOS says it can't verify the app. You approve it once in System Settings, and after that it opens normally. The [install guide](INSTALL.md#3-open-ohm-for-the-first-time) shows exactly how.

## Privacy

- Ohm **never connects to the internet**. No analytics, no tracking, no account.
- It reads only the battery information macOS already shows you.
- It runs in Apple's **app sandbox**, so it can't see your files or touch other apps.

## Check your download (optional)

Each release lists a SHA-256 checksum. To confirm your file is genuine, run this in Terminal and compare the result with the one on the release page:

```bash
shasum -a 256 ~/Downloads/Ohm-1.0.zip
```

## Feedback

Found a bug or have an idea? [Open an issue](../../issues).
