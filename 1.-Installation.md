The installation of bhoptimer is very simple.  
First of all, your server needs to match the requirements.

Server requirements:
1. [Metamod: Source](http://sourcemm.net/downloads.php?branch=stable) and [SourceMod](http://www.sourcemod.net/downloads.php?branch=stable) installed.
2. Counter-Strike: Source or Counter-Strike: Global Offensive. I can only support the Steam versions of the game, so please, use them and refrain from reporting issues with the Steam-less versions.
3. [DHooks](http://users.alliedmods.net/%7Edrifter/builds/dhooks/2.0/) installed.
4. **CS:S only** - [Bunnyhop Statistics](https://forums.alliedmods.net/showthread.php?t=286135) installed.
5. [Chat-Processor](https://github.com/Drixevel/Chat-Processor) installed.

---

Installation: Those steps are written for Windows computers. The Linux/MacOS steps are very similar.
1. Download [bhoptimer-master.zip](https://github.com/shavitush/bhoptimer/archive/master.zip) and extract it to somewhere.
2. Download the latest [stable SourceMod release](http://www.sourcemod.net/downloads.php?branch=stable) for *your* (not the server's) operating system and extract the following folders/files from the "scripting" directory found in SourceMod: `include/`, `spcomp.exe` and `compile.exe` into your scripting directory.
3. Drag-and-drop all files that start with `shavit-` to `compile.exe`.
4. Copy the files from `compiled/` into `addons/sourcemod/plugins/` in your server's directory.
5. Copy `maps/`, `materials/` and `sound/` into your server's directory (`cstrike` or `csgo` usually).
6. Copy `gamedata/`, `translations/` and `configs/` into your server's SourceMod directory - that's `addons/sourcemod/`.
7. Restart your game server, bhoptimer is now ready to use. In some rare cases, the initial database installation may require an additional server restart.