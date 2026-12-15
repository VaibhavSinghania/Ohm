# Installing Ohm

Ohm is a free menu bar app that warns you before your Mac's battery takes damage. Installing takes about two minutes.

**You need:** a Mac laptop (MacBook, MacBook Air or MacBook Pro) on **macOS 13 Ventura or later**. It works on both Apple Silicon and Intel Macs.

---

## 1. Download

1. Go to the [latest release](../../releases/latest).
2. Under **Assets**, click **Ohm-1.0.zip** to download it.
3. Open your **Downloads** folder and double-click **Ohm-1.0.zip**. This unzips it and gives you **Ohm**.

## 2. Move Ohm to Applications

Drag **Ohm** into your **Applications** folder.

Do this before opening it. Ohm can only start by itself at login when it lives in Applications.

## 3. Open Ohm for the first time

Ohm is free, so it isn't registered with Apple's paid developer program. Because of that, macOS asks you to approve it once. After this first time it opens normally.

1. Open **Applications** and double-click **Ohm**.
2. macOS shows a message saying it couldn't verify Ohm. Click **Done** (or **OK** on older macOS). Don't click **Move to Trash** (called **Move to Bin** in some countries).
3. Open the **Apple menu** (top-left of your screen) > **System Settings** > **Privacy & Security**.
4. Scroll down to the **Security** section. You'll see **"Ohm" was blocked to protect your Mac.** Click **Open Anyway**.
5. Enter your Mac password or use Touch ID.
6. If macOS asks once more, click **Open Anyway**.

Ohm opens and shows its welcome window.

> **Don't see Open Anyway?** It only shows for about an hour after you try to open Ohm. Double-click Ohm in Applications again, then go back to Privacy & Security.

> **On macOS 13 Ventura or 14 Sonoma** there's a shortcut: in Applications, right-click (or Control-click) **Ohm**, choose **Open**, then click **Open** in the message. On macOS 15 and later, use Privacy & Security as above.

## 4. Turn on alerts

1. In the welcome window, click **Allow Notifications**.
2. macOS asks whether Ohm can send notifications. Click **Allow**. If you only see **Options**, click it, then choose **Allow**.

That's it. Ohm now lives in your menu bar as a small **heart** followed by your battery percentage. Click it any time to see your battery level, time left and battery health.

Ohm also starts automatically when you log in. macOS may show a one-time notice that Ohm was added as a login item. That's expected.

---

## What Ohm does

- **Low battery alerts** at 20%, 15%, 10% and 5%. At 5% you get a window you can't miss.
- **Overcharge reminders** when your Mac sits at 100% on the charger.
- **Heat warnings** if your battery runs hot for a few minutes.
- **Battery health** at a glance in the menu bar panel.

Click the heart, then **Settings**, to choose which alerts you get or to stop Ohm starting at login. To silence everything for a while, tick **Pause alerts** in the panel.

## Privacy

- Ohm **never connects to the internet**. It has no analytics, no tracking and no account.
- It only reads battery information that macOS already shows you.
- It runs in Apple's **app sandbox**, which stops it from reading your files or touching other apps.

---

## Troubleshooting

**The heart has a line through it, or the panel says "Alerts are off"**
Notifications for Ohm are turned off. Click the heart, then **Open Settings**, and turn on **Allow notifications** for Ohm. You can also go to **System Settings** > **Notifications** > **Ohm**.

**The panel says "Alerts aren't set up"**
You closed the welcome window before allowing notifications. Click the heart, then **Turn On Alerts**, and click **Allow**.

**I can't find the heart in the menu bar**
On MacBooks with a notch, menu bar icons can hide behind the camera when the bar is full. Quit an app or two that has a menu bar icon and the heart will appear.

**"Ohm is damaged and can't be opened"**
The download was likely interrupted. Delete Ohm, download the zip again and repeat the steps above.

If you're comfortable with Terminal, this also clears the first-open check after you've moved Ohm to Applications:

```bash
xattr -dr com.apple.quarantine /Applications/Ohm.app
```

**Check your download is genuine (optional)**
Each release lists a SHA-256 checksum. In Terminal, run:

```bash
shasum -a 256 ~/Downloads/Ohm-1.0.zip
```

The long code it prints should match the one on the release page exactly.

---

## Updating Ohm

1. Click the heart, then **Quit**.
2. Download the new zip from the [latest release](../../releases/latest) and unzip it.
3. Drag the new **Ohm** into Applications and choose **Replace**.
4. Open it. If macOS blocks it, approve it in **Privacy & Security** exactly as in step 3 above.
5. macOS may then say **"Ohm" is from an unidentified developer and differs from previously opened versions**. This is expected after an update: it's macOS checking that the new version may use your existing Ohm settings. Click **Open Anyway**.

Your settings carry over.

---

## Uninstall

1. Click the heart, then **Quit**.
2. Drag **Ohm** from Applications to the Trash (Bin).
3. Optional, to remove Ohm's saved settings: in Finder choose **Go** > **Go to Folder…**, enter `~/Library/Containers/com.vaibhavsinghania.ohm` and move that folder to the Trash (Bin).

If Ohm still appears under **System Settings** > **General** > **Login Items**, select it there and click the **−** button.
