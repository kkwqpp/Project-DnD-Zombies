# Dark And Darker: Zombies

A fan-made mashup of Black Ops II Zombies and Dark and Darker, built in Godot 4.7.2. You play the Town map with the Fighter class, alone or in co-op, with Dark and Darker lighting and classic combat.

This repository holds releases only. It contains no game files and none of the game's own source code. The download also carries the source code of the open-source file readers it includes, as their licenses require.

**Download:** [latest release](https://github.com/kkwqpp/Project-DnD-Zombies/releases/latest)

## What you need
- Windows.
- Black Ops II, with its Zombies maps, installed on the same PC.
- Dark and Darker installed on the same PC.
- About 9 GB of free disk space for the game folder.

The launcher reads your own copies of both games on your own PC when you press "Set up". No files from either game are in the download. The launcher only reads your two game folders. It never changes them.

## How to install
1. Open the Releases page of this repository and download `DarkAndDarkerZombies-Setup-<version>.zip`.
2. Unzip all of it into an empty folder. Do not run the files from inside the zip.
3. Double-click `Dark And Darker Zombies.cmd`.
4. Pick the Black Ops II folder and the Dark and Darker folder. The launcher finds both through Steam if it can.
5. Press **Set up**. It took about 6 minutes on our test PC. If you close the window during Set up, the next start continues where it stopped.
6. Press **Start game**.

If a folder is not right, the launcher shows one line that says what is wrong.

## Windows SmartScreen
The programs are not code-signed. Windows SmartScreen shows "unknown publisher" the first time you run them. Click **More info**, then **Run anyway**.

## Antivirus
Every release is scanned before it is linked here.

v1.0.9.696, patch 1 (2026-12-07):
- `DarkAndDarkerZombies-Setup-1.0.9.696.2612071141.zip`: 0 of 40 engines flagged it on VirusTotal. [Report](https://www.virustotal.com/gui/file/ecbffb0bb13f4eaba159f06f4d002671622a040490f9f1739f211d1a0b791592)
- `dadz-1.0.9.696.2612071141-public.zip` (the update package): 0 of 39 engines flagged it on VirusTotal. [Report](https://www.virustotal.com/gui/file/5955a549455ad0dac1840754ed8038c54b2c725d823c66bcb928b79aba2a67ba)
- Windows Defender (signatures 1.463.649.0): no threats in the 3 release files.

The programs are not code-signed, so a new release can sometimes get a false flag from a few engines.

If the game closes the moment you get a Pack-a-Punched weapon, update your graphics driver.

## Co-op
The lobby is like the Black Ops II lobby. One player presses **Host Game**. The others press **Join Game**. Solo is also there.

- The host does not need to open a port by hand first. When the host presses Host Game, the game opens UDP port 24645 and asks the router to forward it (UPnP). The game shows an invite code.
- The host gives the code to friends. A friend types the code into Join Game.
- There are two codes: an outside code for friends on the internet (only given when the router accepted the UPnP request and the router's outside address is public) and a LAN code for friends on the same home network.
- If your friends cannot reach you, turn on UPnP in your router first. If your router does not support UPnP, you can forward UDP port 24645 to the host PC yourself. A friend then types the host's internet address and port (`address:24645`), a space, and the last 6 characters of the invite code (the join key). This way has not been tested.
- A party has up to 4 players.

Co-op is **not tested over the internet yet**.

## Updates
The launcher checks this repository for updates. Every update is checked (signature and file hashes) before anything changes, and your settings and built files are kept.

## Not affiliated
This is an unofficial fan project. It is not affiliated with Activision or IRONMACE.

Fan site: https://dadzombies.pages.dev
