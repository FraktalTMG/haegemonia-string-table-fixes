This is a bugfix for Haegemonia: Legions of Iron.

## Description
Somewhere between the original v1.0 release version and the final official patch, the devs at Digital Reality intended to migrate the names of script-generated ships to the game's string table files, but left the process unfinished by replacing the name strings in the mission scripts with pointers at the string table, but did not actually add these entries to the string table files themselves. Since the game does not crash if it encounters a missing string table entry, this problem slipped under the radar and shipped out with the official patch, causing over a hundred ship names in-game to become blank. As the Steam release of the game uses the latest official patch, it is also affected.

This bugfix restores all missing ship names from the original v1.0 English release version. Tested on the official 1.09 Steam release, but should work for any patch version.

## Contents
* FIXES.txt is a new string table file that contains the missing ship names.
* gametexts.inf is a modified version of the v1.09 file that enumerates the string files for each language, seamlessly hooking the new file into the game regardless of localization.

## Usage
To install:
* Back up the gametexts.inf file located under Game_Inf/GameText in the game's installation folder. _This is important:_ if the fix is subsequently uninstalled, not restoring the original file will cause an abnormal program termination crash on startup.
* Copy the Game_Inf folder of this repo into the game's installation folder, merging it with the existing folder structure.

To uninstall:
* Delete FIXES.txt
* Restore the backup of gametexts.inf

## Legal disclaimers
This project is an UNOFFICIAL bugfix not in any way affiliated with or endorsed by Digital Reality or Microids.

Developed using Digital Reality's official modding tools, modified and supplied by [.Nx](https://github.com/cat-rush). The release contains no proprietary code or official game assets of any kind.

No AI tools or assistance were used.
