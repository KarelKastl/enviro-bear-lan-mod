# Enviro-Bear 2000 LAN Mod

Drive through the same forest with up to three other bears. This unofficial mod for Justin Smith's *Enviro-Bear 2000* adds local multiplayer for 2–4 players, configurable rounds and a shared scoreboard. The host can also enable bonus points for collisions and a roaming Yeti.

## Download and install

You need Python 3.9 or newer to prepare the modded copy, and the original **Windows** game archive. On Linux, run the game through Wine.

1. Open the game's itch.io page and choose **Download Now**. To download for free, select **No thanks, just take me to the downloads**, then download **Windows – EnviroBear2000.zip**. [Captain Games on itch.io](https://captaingames.itch.io/enviro-bear-2000)
2. In this repository's **Releases** section, open **v3.1** and download `EnviroBearMultiplayer-Mod-v3.1.zip` from **Assets**. Extract the mod ZIP. The original game ZIP can stay zipped.
3. Open a terminal in the extracted mod folder, where `install_mod.py` is located, and run the command for your system. Change the path if the original ZIP is saved elsewhere.

**Windows (PowerShell)**

```powershell
python install_mod.py "$env:USERPROFILE\Downloads\EnviroBear2000.zip"
```

Use `py -3` in place of `python` if that's how you normally run Python on Windows.

**Linux**

```bash
python3 install_mod.py "$HOME/Downloads/EnviroBear2000.zip"
```

The installer checks the original files and creates a new `EnviroBear2000-LAN-v3.1` folder next to the game ZIP. The original game stays intact. Open the new folder and run `BearLobby.exe`. On Linux, open a terminal in the new folder and run `wine BearLobby.exe`.

## Play on a local network

Everyone uses the same mod version and joins the same local network. BearLobby currently uses Czech menu labels.

- **Host a game.** Choose **LAN — hostitel** and click **Vytvořit lobby**. Share the IPv4 address shown in the lobby with the other players. Click **Spustit hru** once everyone has joined.
- **Join a game.** Choose **LAN — připojit k hostiteli**, enter a player name and the host's IPv4 address, then click **Připojit se**.
- **Start the next round.** Press **Enter** at the scoreboard. The next round starts when everyone is ready.

The default TCP ports are **28700** for the lobby and **28701** for the game. Player names should use plain ASCII. See the [detailed Czech installation and troubleshooting guide](INSTALACE.md).

## About this release

The v3.1 package was verified against the Windows ZIP from Captain Games. Two locally installed instances completed three automated rounds with matching maps and scoreboards. The v3.1 mod was also tested on a physical LAN between Windows and Linux Mint with Wine through the start of the second round.

The release asset contains the LAN mod and its installer. The installer builds `EnviroBearExtended.exe` locally from your own copy of Justin Smith's game. The bundled pefile library includes its MIT license.
