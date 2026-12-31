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
   your main display until you choose a specific one. If Wisp can identify the tracked display, the screen menu
   marks it **Tobii**. If that’s the wrong screen, choose **Fine-tune → Set up Tobii display**.
2. In **Tracking**, check **Screen curve**. Choose the radius printed in your monitor’s specs if the automatic
   choice is off. The viewing distance is an estimate.
3. If you haven’t calibrated the tracker, choose **Fine-tune** and then **Redo Tobii’s calibration**.
   Wisp opens Tobii’s tool or Tobii Experience. A new Tobii calibration replaces the baseline for Wisp’s
   corrections. Use an accuracy check first if you only want to see how well your setup works.

## Use Studio

Right-click the tray icon and choose **Open Wisp**. Closing the window leaves Wisp in the tray.
Use **Ctrl+1**, **Ctrl+2** and **Ctrl+3** to switch tabs.

- **Bubble** lets you pick Bubble, Ring, Glow or Dot and change the color, size, opacity and smoothing.
  The bubble glides between readings, catches up on quick glances and holds steady while you read.
  Try your current smoothing first, or start at 50%. Lower it for a quicker response or raise it for gentler
  movement. You can change smoothing without recalibrating. If the tracker can’t see you, move your pointer
  over the preview to try a look. The pointer only moves the preview.
- **Tracking** shows your viewing distance and lets you manage screen curve, fixed spots and click learning.
- **Settings** lets you choose a theme, try the alignment grid or a different background, and check for updates.
  **Start in tray with Windows** starts Wisp quietly with the bubble hidden. **Show bubble on open** applies
  when you launch Wisp normally.

Click the shortcut next to the bubble button to change it. Use a function key or hold Ctrl or Alt with another key.
The three-dot menu lets you save a favorite look, restore it or reset the bubble. If you use Ghost, Wisp can copy
its look on first launch or from this menu.

## Check accuracy

Choose **Fine-tune → Check accuracy**. Before starting, look at the center and check the screen, curve and
estimated distance. Look at each dot and press **Space** or click anywhere while still looking at it.
Press **S** to skip. The check estimates where the bubble would land using your active correction and
click adjustment. It never saves samples or changes your calibration.

The nine dots measure average error in centimeters at the center, left and right. Lower is better. A dash
means there wasn’t enough data. The combined side score needs readings from both sides. If one side is hard
to reach, try sitting a little farther back and choose **Check again**. When you measure the same dots,
the previous scores and estimated viewing distance stay on the card until you close the window. Wisp also
flags a side where it often saw only one eye. Use the position you can comfortably keep while playing.

[Tobii’s recommended screen sizes](https://help.tobii.com/hc/en-us/articles/209528789-Using-an-eye-tracker-on-a-larger-screen-than-recommended)
go up to 30 inches for 21:9 displays. On wider panels, accuracy can fall off near the edges.

## Fine-tune a screen

Wisp keeps a separate result and curve for each display. Fine-tuning changes the Wisp bubble only.
Sit the way you normally do and choose **Fine-tune**.

- **Fine-tune at my pace** waits for you to look at each dot and press Space or click.
- **Hands-free fine-tuning** moves on when your gaze settles. You can still press Space or click to confirm.
  If a dot is hard to reach, use **Skip this dot** or press **S** when offered.

On ultrawides, Wisp starts with 15 inner dots. When **Review now** appears, press **F** to review what
you have, or continue to the edges. Wisp needs at least 12 inner dots covering all five columns to offer
early review. Press **S** to skip a difficult outer dot and its repeat. **Esc** stops the run.

The full pass covers 25 positions in 35 looks, plus repeats when outer readings disagree. On an ultrawide
with a complete inner grid and too few outer dots, Wisp labels the sides unmeasured. The result
estimates error by leaving one position out at a time. Select a score or use the arrow keys
to compare. Hold **V** to move the results out of the way. Choose **Keep new result** to save the new correction.
Wisp reuses earlier calculations to speed up review when you have multiple saved runs.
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

If the first picture or a frame transfer stalls for three seconds, Stream View goes black and retries on
the selected screen. You can keep sharing the same window while Wisp reconnects.

## Updates and troubleshooting

Wisp checks for updates shortly after launch and every hour. Choose **Update** in the window or tray to install one.
You can also choose **Check for updates** in **Settings**.

- **Tracker offline** means you should check the USB connection and Tobii Service. For **Software missing**,
  install Game Hub or Ghost. Wisp retries automatically.
- **Screen missing** means your pinned display is unavailable. Reconnect it or choose another above the preview.
- If you see two bubbles, turn off Ghost’s preview. If a game hides the bubble, use borderless or windowed mode.
  OBS display capture can see the desktop bubble. Game capture usually can’t.
- If the shortcut is already in use, choose another one in Studio.
- If the bubble drifts, check the selected screen and its curve. Run **Check accuracy** before changing a saved result.
- If the tracker disconnects during setup, leave the dots open. Wisp waits for a new reading on the current dot.

## Privacy

Live gaze stays on this PC. Wisp holds about three seconds of recent samples in memory. It releases the tracker
when the bubble is hidden and the window is closed or minimized, unless you’re fine-tuning.

Wisp stores settings, corrections and fixed spots under `%APPDATA%\app.wisp.desktop`. **Keep new result** saves
the calibration to `calibrations.json` and retains details of up to five runs in `fine-tune-runs`, with the latest
also in `last-fine-tune.json`. These include brief samples of gaze, eye positions and head pose around each dot.
When upgrading, Wisp keeps the old `tuning.json` as a backup.

Click learning keeps up to 24 differences in memory. The local diagnostic log includes summary error and adjustment
figures. Wisp contacts GitHub to check for and download updates. Sharing a stream view is handled by the streaming app.
