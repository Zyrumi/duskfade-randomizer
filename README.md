<p align="center"><img src="assets/logo.png" alt="Duskfade Randomizer by Zyrumi" width="600"></p>

A randomizer for Duskfade on Steam. Items, chests, cogwheels, Gasha coins, music boxes, level exits and (if you want) teleport pads are shuffled, all fixed by a seed number, so a friend with the same share code plays the same run. Every seed is checked so it can be finished with the options you picked.

**This is a beta.** It has been played start to finish, but you will find rough edges, and a seed can still expect something of you that it shouldn't. Reports of what went wrong are the most useful thing you can send right now (see below).

## Download and install

Get the latest zip from [Releases](../../releases). Unzip it somewhere outside the game folder, close Duskfade, and run Setup.exe. Setup finds the game through Steam and puts everything in place: the UE4SS mod loader, the randomizer mod and its helper, plus a "Duskfade Randomizer" shortcut on your desktop and in the Start menu. You don't need Python or anything else.

Windows may say it protected your PC, because the files are not signed. Pick "More info" and then "Run anyway". To update, download the newer zip and run Setup again; your seeds are kept.

## Playing

Start the game with the Duskfade Randomizer shortcut. The first time, open Randomizer on the main menu, pick your options and choose Start new seed, then go back, pick Play and start a New Game in one of the seed's three save slots. Your normal saves are never touched while a seed is on, and starting Duskfade from Steam as usual plays the normal game.

The tracker (its own Start menu shortcut) lists the spots you can reach, level by level, and updates while you play. The README.txt inside the zip explains every option, the shop, the tracker and how to uninstall.

## Reporting a problem

Open an [issue](../../issues/new/choose) and pick the kind that fits. These help the most:

- the **share code** of your seed (Randomizer page, Copy share code)
- the randomizer version (in the zip's name) and what you were doing when it went wrong
- `randomizer.log` from the DuskfadeRandomizer folder inside the game folder, for crashes and anything that didn't work

If a seed expected you to reach a spot you couldn't, or you reached something with a trick, a glitch or by going out of bounds, the Logic Report shortcut makes a file of what you reached in that seed. Tag what needed a trick, save it, and attach the file to a Logic report issue. Your tracker marks go along too, so places you got stuck can become rules for future seeds.

## Credits

Duskfade is made by its developers; this is a fan project and not affiliated with them. You need your own copy of the game on Steam. UE4SS is made by the UE4SS team and is included under its MIT license.
