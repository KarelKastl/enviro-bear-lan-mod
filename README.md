# Enviro-Bear 2000 LAN Mod

Drive through the same forest with up to three other bears. This unofficial mod for Justin Smith's *Enviro-Bear 2000* adds local multiplayer for 2–4 players, configurable rounds and a shared scoreboard. The host can also enable bonus points for collisions and a roaming Yeti.

## Download and install

### Windows

1. Download **Windows – EnviroBear2000.zip** from the game's itch.io page. Select **Download Now**, then **No thanks, just take me to the downloads** for the free download. Keep the game ZIP as it is. [Captain Games on itch.io](https://captaingames.itch.io/enviro-bear-2000)
2. Download [`Install-LAN-Mod.exe`](Install-LAN-Mod.exe) using the download button on its GitHub file page. If you already used **Code → Download ZIP**, extract the repository ZIP once and find the installer in its top-level folder.
3. Double-click `Install-LAN-Mod.exe` and select the original `EnviroBear2000.zip`. The installer creates a new `EnviroBear2000-LAN-v3.1` folder next to the game ZIP and shows the exact path when it finishes.
4. Open that folder and double-click `BearLobby.exe`.

### Linux

Download and extract [the Python installer ZIP](release/EnviroBearMultiplayer-Mod-v3.1.zip). Open a terminal in the extracted folder containing `install_mod.py`. Use Python 3.9 or newer and replace the example path with the location of your original **Windows** game ZIP.

```bash
python3 install_mod.py "/path/to/EnviroBear2000.zip"
```

Open a terminal in the new `EnviroBear2000-LAN-v3.1` folder and run `wine BearLobby.exe`. Both installers check the original files and leave the original archive intact.

## Play on a local network

Everyone uses the same mod version and joins the same local network. BearLobby currently uses Czech menu labels.

- **Host a game.** Choose **LAN — hostitel** and click **Vytvořit lobby**. Share the IPv4 address shown in the lobby with the other players. Click **Spustit hru** once everyone has joined.
- **Join a game.** Choose **LAN — připojit k hostiteli**, enter a player name and the host's IPv4 address, then click **Připojit se**.
- **Start the next round.** Press **Enter** at the scoreboard. The next round starts when everyone is ready.

The default TCP ports are **28700** for the lobby and **28701** for the game. Player names should use plain ASCII. See the [detailed Czech installation and troubleshooting guide](INSTALACE.md).

## About this release

The v3.1 package was verified against the Windows ZIP from Captain Games. Two locally installed instances completed three automated rounds with matching maps and scoreboards. The v3.1 mod was also tested on a physical LAN between Windows and Linux Mint with Wine through the start of the second round.

The installers build `EnviroBearExtended.exe` locally from your own copy of Justin Smith's game. The Python package includes the pefile library and its MIT license.
