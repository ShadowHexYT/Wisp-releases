<p align="center"><img src="icon.png" width="128" alt="Wisp"></p>

<h1 align="center">Wisp</h1>
<p align="center">Shows where your eyes are looking, right on your screen.</p>

Wisp is a small Windows tray app for the Tobii Eye Tracker 5. It draws a bubble where you look, on top of whatever
you're doing. Clicks go straight through it.

Tobii Ghost can show a preview like this too, but getting to it took three apps. Wisp reads the tracker itself, so
one shortcut is enough.

## Install

Install Wisp from FrozenKingdom or OneStop, or download the file ending in `_x64-setup.exe` from the
[latest release](https://github.com/ShadowHexYT/Wisp-releases/releases/latest) and run it.
Install Tobii Game Hub or Tobii Ghost before connecting Wisp to your tracker.

## Use it

- Press **Ctrl+Alt+G**, or left-click the tray icon, to show or hide the bubble.
- Right-click the tray icon to open the window, open Tobii Ghost, or quit. Closing the window keeps Wisp in the tray.
- In the window, pick the look (Bubble, Ring, Glow or Dot), color, size, opacity and smoothing. The preview at the top
  follows your eyes.
- You can also change the shortcut, have the bubble show when Wisp opens, and start Wisp with Windows.
- With more than one screen, set **Screen** to the one your tracker is mounted on. It starts on your main screen.
- **Calibration > Fine-tune with Wisp** makes the bubble more accurate. You look at 25 dots and press Space or click at
  each one, which takes about two minutes.
  Afterward you can try the new and the old one and keep either. Set **Screen curve** first (800R, 1000R...). It only changes Wisp's bubble, not games. Do it again if you move the tracker or your chair.
- **Fix a spot**: if the bubble is a little off, look at the mouse pointer and press **Ctrl+Alt+F**. Green means it learned
  that spot, orange means try again. The Calibration menu can undo the last one or forget them all.
- **Learn from my clicks**: people look at what they click, so Wisp uses your clicks to correct small shifts by itself. It
  ignores games that hide the mouse pointer. You can turn it off in the Calibration menu.
- **Hide it from me, show it on stream** takes the bubble off your screen and opens a hidden window, "Wisp Stream View",
  with your screen plus the bubble. Share that window in your stream app. Choose the sound separately, because the
  window has none.
- Wisp looks for a new version when it starts and every hour. Press **Update** at the top of the window to install it, or
  pick **Check for updates** in the three-dot menu.
- If Tobii Ghost is installed, Wisp copies its shape, color, size, opacity and smoothing the first time it opens. The
  three-dot menu can copy them again.

## What it needs

- Windows 10 or 11, 64-bit, and a Tobii Eye Tracker 5.
- Tobii's driver software, with the Tobii service running.
- **Tobii Game Hub or Tobii Ghost installed.** Wisp needs a file from one of them to talk to the tracker. Neither has
  to be open.
- A calibrated tracker. **Calibration > Redo Tobii's calibration** starts Tobii's own tool. It comes with Game Hub; without it, Tobii Experience opens instead.

## Limits

- The bubble can't appear over games in exclusive fullscreen. Use borderless or windowed mode.
- In OBS, display capture sees the bubble. Game capture normally doesn't.
- If Ghost's own preview is on too, you'll see two bubbles. Wisp tells you when that happens. Turn one off.
- The bubble shows on one screen at a time.
- The stream view shows everything on that screen, like sharing the whole screen does. Changing the Screen setting
  closes it: turn it on again and share the new window.

## Privacy

Wisp processes live gaze on your PC and never sends it anywhere. Fine-tuning saves
a correction and the numbers from its last 5 runs on this PC, in `%APPDATA%\app.wisp.desktop`. For each look at a dot, that includes
up to about 2.5 seconds of what the tracker reported (gaze point, eye positions, head position). Where you click is only compared with where you look, and the last 24
differences stay in memory. When the bubble is hidden and the
window is closed or minimized, Wisp lets go of the tracker.

The only thing Wisp goes online for is checking GitHub for a new version and downloading it.

## If something's wrong

- **"Can't reach the eye tracker"**: check the USB cable, then check that the Tobii service is running in Windows
  Services.
- **"Wisp needs Tobii Game Hub or Tobii Ghost installed"**: install either one. Wisp keeps checking, so you don't need
  to restart it.
- **The shortcut does nothing**: another app may be using it. Pick a different one in the window.
- **The bubble is off target**: check the Screen setting, then pick Calibration > Fine-tune with Wisp.
