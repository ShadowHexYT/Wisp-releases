<p align="center"><img src="icon.png" width="128" alt="Wisp"></p>

<h1 align="center">Wisp</h1>
<p align="center">Show where you’re looking with a click-through bubble.</p>

Wisp runs in the Windows tray and reads your Tobii Eye Tracker 5 directly. Press **Ctrl+Alt+G** or click
the tray icon to show or hide the bubble. Your clicks pass through it to the game or app underneath.

## Install

Find **Wisp** under **Apps** in FrozenKingdom or OneStop. You can also download the Windows installer
ending in `_x64-setup.exe` from the [latest release](https://github.com/ShadowHexYT/Wisp-releases/releases/latest).

## Set up your tracker

You’ll need 64-bit Windows 10 or 11, a Tobii Eye Tracker 5, the Tobii driver and service, and either Tobii Game Hub
or Tobii Ghost installed. Wisp uses a file from Game Hub or Ghost. You can leave both apps closed.

1. Open Wisp. Use the resolution above the preview to choose the screen with your tracker. Wisp follows
   your main display until you choose a specific one.
2. In **Tracking**, check **Screen curve**. Choose the radius printed in your monitor’s specs if the automatic
   choice is off. The viewing distance is an estimate.
3. If you haven’t calibrated the tracker, choose **Fine-tune** and then **Redo Tobii’s calibration**.
   Wisp opens Tobii’s tool or Tobii Experience.

## Use Studio

Right-click the tray icon and choose **Open Wisp**. Closing the window leaves Wisp in the tray.
Use **Ctrl+1**, **Ctrl+2** and **Ctrl+3** to switch tabs.

- **Bubble** lets you pick Bubble, Ring, Glow or Dot and change the color, size, opacity and smoothing.
  Lower smoothing follows quick glances faster. If the tracker can’t see you, move your pointer over the preview
  to try a look. The pointer only moves the preview.
- **Tracking** shows your viewing distance and lets you manage screen curve, fixed spots and click learning.
- **Settings** lets you choose a theme, try the alignment grid or a different background, and check for updates.
  **Start in tray with Windows** starts Wisp quietly with the bubble hidden. **Show bubble on open** applies
  when you launch Wisp normally.

Click the shortcut next to the bubble button to change it. Use a function key or hold Ctrl or Alt with another key.
The three-dot menu lets you save a favorite look, restore it or reset the bubble. If you use Ghost, Wisp can copy
its look on first launch or from this menu.

## Fine-tune a screen

Wisp keeps a separate result and curve for each display. Fine-tuning changes the Wisp bubble only.
Sit the way you normally do and choose **Fine-tune**.

- **Fine-tune at my pace** waits for you to look at each dot and press Space or click.
- **Hands-free fine-tuning** moves on when your gaze settles. You can still press Space or click to confirm.
  If a dot is hard to reach, use **Skip this dot** or press **S** when offered.

There are 25 positions and 35 looks, plus repeats when the outer dots disagree. The result shows the
average error near the center and at the sides. Smaller numbers are better. Select a score or use the arrow keys
to compare. Hold **V** to move the results out of the way. Choose **Keep new result** to save the new correction.
Canceling leaves your saved result alone. You can turn it off and restore it later in **Tracking**.

After fine-tuning, look at the mouse pointer and press **Ctrl+Alt+F** to fix a single spot.
Green means Wisp saved it. Orange means try again. Use **Fixed spots** in **Tracking** to undo a fix or clear them.
**Learn from clicks** uses small differences between your gaze and a visible pointer to adjust for how you’re
sitting. Turning it off clears the current adjustment.

## Share the bubble

Turn on **Only show on stream** and share the window named **Wisp Stream View** in your streaming app.
Viewers see **everything on the selected screen**, including notifications, plus the bubble when it’s on.
Choose audio separately. You won’t see the bubble on your desktop while this mode is active.

Hiding the bubble leaves the screen visible to viewers. Choose **Stop stream view** in the tray or turn off the switch
to close Wisp’s capture, then stop sharing in your streaming app. If you switch screens, start a new stream view
and share the new window.

## Updates and troubleshooting

Wisp checks for updates shortly after launch and every hour. Choose **Update** in the window or tray to install one.
You can also choose **Check for updates** in **Settings**.

- **Tracker offline** means you should check the USB connection and Tobii Service. For **Software missing**,
  install Game Hub or Ghost. Wisp retries automatically.
- **Screen missing** means your pinned display is unavailable. Reconnect it or choose another above the preview.
- If you see two bubbles, turn off Ghost’s preview. If a game hides the bubble, use borderless or windowed mode.
  OBS display capture can see the desktop bubble. Game capture usually can’t.
- If the shortcut is already in use, choose another one in Studio.
- If the bubble drifts, check the selected screen and its curve, then fine-tune again.

## Privacy

Live gaze stays on this PC. Wisp holds about three seconds of recent samples in memory. It releases the tracker
when the bubble is hidden and the window is closed or minimized, unless you’re fine-tuning.

Wisp stores settings, corrections and fixed spots under `%APPDATA%\app.wisp.desktop`. **Keep new result** saves
the calibration to `calibrations.json` and retains details of up to five runs in `fine-tune-runs`, with the latest
also in `last-fine-tune.json`. These include brief samples of gaze, eye positions and head pose around each dot.
When upgrading, Wisp keeps the old `tuning.json` as a backup.

Click learning keeps up to 24 differences in memory. The local diagnostic log includes summary error and adjustment
figures. Wisp contacts GitHub to check for and download updates. Sharing a stream view is handled by the streaming app.
