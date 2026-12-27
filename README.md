# Widescreen Patch for WOTLK Login, Character Select, and Loading Screens

The loading screens don't scale correctly on 16:9 monitors, and they're even worse on a 21:9. So this patch corrects that by adding an overlay over the loading screens, filling in the gaps on the sides. For 21:9 resolutions, it also corrects the character selection screens and login screen (it unlocks the sides, and stretches the sky background in the scene - no zoom in issues).

Every loading screen now sits inside a rune ring over a map of Azeroth, with the original art in the middle. The login screen also becomes an animated Lich King scene with snow, mist and glowing runes.
 
Two formats:
- 21:9: the full overlay. Also removes the black bars from the login and character screens, and corrects the zoom and backgrounds in the character menus.
- 16:9: the same overlay at the same height, cut at the sides.
 
The new login screen is optional in both.

| Loading Screen Overlay | New Login Screen |
|:---:|:---:|
| <img src="assets/loading-screen-overlay.png"> | <img src="assets/login-screen.png"> |

## New Overlays

**New overlays are now uploaded under overlay-versions. Download additional overlays to further customize the look of your loading screens.**

<img src="overlay-versions/overlay-1.png">

## Future Plans

Currently all loading screens use the same overlay. Future update will introduce different ones based on the area and expansion (Outland map and a green tint for TBC; Northrend map and blue tint for WOTLK).

## Installation

How to install:
1. Close the game.
2. Extract everything into your WoW folder, next to Wow.exe.
3. Windows: double-click "Widescreen START.bat". Linux: run "sh widescreen-start.sh" in a terminal.
4. Choose your format, and whether you want the new login screen.
 
Run it again to change your choices or to uninstall. The download contains no game files: the patch is made from your own client, so your other patches are kept.

Requirements: WoW 3.3.5a, build 12340, 64-bit Windows or Linux.
 
Please note: this changes Wow.exe (a backup is kept) and interface files. Some servers do not allow modified clients, so check the rules first.

## Your own pictures

Make a folder named "wow-ultrawide-custom" inside "wow-widescreen" and put your own
overlay.png (transparent in the middle) or login.png in it, both 3440x1440. Then run
the program again.
