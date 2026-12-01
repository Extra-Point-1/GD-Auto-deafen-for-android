<p align="center">
  <img src="icon.png" width="128" alt="GD Auto Deafen icon">
</p>

# GD Auto Deafen

Auto deafen for Discord while you play Geometry Dash on Android.

You pick a percentage. When your attempt reaches it, the mod deafens you in Discord. When the attempt ends (death, completion, retry, quitting the level, or turning the mod off), it undeafens you again.

It's free. No account, no sign-in, no payment.

> Fan-made and unofficial. Not affiliated with RobTop Games or Discord.

## Download

Everything is on the [Releases](../../releases) page.

| File | What it's for |
|---|---|
| `GD-Auto-Deafen-Bridge.apk` | The companion app (Android 6+) |
| `gdautodeafen.bridge.geode` | The mod for Geometry Dash 2.208 (2.2081) |
| `gdautodeafen.bridge-2.209.geode` | The mod for Geometry Dash 2.209 (2.2091) |

You need the APK and the mod file that matches your game version.

## What you need

- Android 6 or newer
- Geometry Dash with [Geode](https://geode-sdk.org) installed (2.208 or 2.209)
- Discord on the same phone, set to English
- Geometry Dash and the companion app running on that same phone

## Setup

1. Install `GD-Auto-Deafen-Bridge.apk`.
2. Open the app and turn on Accessibility access for it.
3. Turn on Notification access too. This lets the app press the Deafen button in Discord's call notification.
4. In the app, tap the download button for your game version (2.208 or 2.209).
   - If you gave the app All-files access, it puts the mod straight into Geode's mods folder.
   - If not, it saves the file to your Downloads folder and you move it into Geode's `mods` folder yourself.
   - You can also just download the `.geode` file from Releases and do it by hand.
5. Join a Discord voice call, open Geometry Dash and start a level.
6. Pause the game. There's a green AUTO button on the right side of the pause menu.

## Using it

Tap AUTO in the pause menu to open the settings:

- On/off switch
- Percentage from 1 to 100 (default is 50)
- Rule:
  - Whole level uses the percentage shown on screen.
  - After start counts from where the attempt started, so start positions and practice checkpoints work.
- Deafen and Mute buttons if you want to do it manually
- Test button to check that everything is connected

There's also a status line. If something fails, the error shows up there.

If you were already deafened by hand before the attempt, the mod won't undeafen you at the end. It only undoes what it did itself.

## How it works

The mod and the companion app talk to each other on your phone only (`127.0.0.1`). When you hit your percentage, the mod tells the app to deafen you. The app then either presses the Deafen action in Discord's voice call notification, or if Discord doesn't offer one, uses Discord's Mobile Voice Overlay (it has to be enabled and visible).

After pressing, the app checks the state again and only says it worked if the change really happened.

## Testing

Tested on a real phone and with 3 testers before release.

## Known issues

- Discord has to be in English, because the app matches button labels.
- Some Discord versions don't give a Deafen action in the call notification (the error shows as `notification_no_actions`). Use the Mobile Voice Overlay in that case.
- Battery optimization can kill the accessibility service. If AUTO stops working after a while, turn off battery optimization for the app.
- Android only.
- The AUTO button is placed so it stays clear of other mods' buttons in the pause menu. If it looks off on your setup, let me know.

## Credits and AI use

Made by ExTra PoiNt.

I want to be upfront about how this was built:

- I started the project and made around 80% of it myself.
- Around 15% was built with AI. I handed the project over to an AI assistant to fix some bugs and rewrite some files.
- Around 5% was done by Lucy, who fixed bugs and helped with some simple things.

These numbers are my own honest estimates, not exact measurements.

## Updates

New versions are posted on the [Releases](../../releases) page. To get notified, press Watch at the top of this repo, then Custom, then Releases.

To update, install the new APK over the old one, then use the download button in the app again to update the mod. Update news is also posted on the Discord server.

## Support

Questions, bugs or feedback: join the Discord server linked in the About section of this repo.

When you report a problem, include your Android version, Discord version, game version (2.208 or 2.209) and the status line from the AUTO window.
