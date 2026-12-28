<p align="center"><img src="assets/logo.png" alt="Duskfade Randomizer by Zyrumi" width="600"></p>

A randomizer for Duskfade on Steam. Items, chests, cogwheels, Gasha coins, music boxes, level exits and (if you want) teleport pads are shuffled, all fixed by a seed number, so a friend with the same share code plays the same run. Every seed is checked so it can be finished with the options you picked.

**This is a beta.** It has been played start to finish, but you will find rough edges, and a seed can still expect something of you that it shouldn't. Reports of what went wrong are the most useful thing you can send right now (see below).

## Download and install

Get the latest zip from [Releases](../../releases). Unzip it somewhere outside the game folder, close Duskfade, and run Setup.exe. Setup's window shows what it will put in the game folder (the UE4SS mod loader, the randomizer mod and its program) and the Duskfade folder it found through Steam, which you can change, and lets you pick the desktop and Start menu shortcuts. Nothing is written until you press Install. It ends with how to start your first seed. You don't need Python or anything else.

Windows may say it protected your PC, because the files are not signed. Pick "More info" and then "Run anyway". To update, download the newer zip, run Setup again and press Update; your seeds are kept.

To uninstall, pick "Uninstall Duskfade Randomizer" in the Start menu (or Remove in Setup). It keeps your seeds unless you tick a box, keeps UE4SS if other mods use it, and never touches your normal saves.

## Playing

Start the game with the Duskfade Randomizer shortcut. The first time, open Randomizer on the main menu, pick New seed, choose your options and pick Start new seed. That takes you back to the main menu, where you pick Play seed and start a New Game in one of the seed's three save slots. Earlier seeds on the Randomizer page takes you back to a seed you've played before. Your normal saves are never touched while a seed is on, and starting Duskfade from Steam as usual plays the normal game.

Press M in the game for a map of the area you are in, with you, the path you walked and the spots you haven't found yet. The pause menu's TRICKS button shows how to do the movement tricks, each with a short clip. If you get stuck, hold T to warp to the level's teleport pad or back to Tick Town.

The tracker (its own Start menu shortcut) lists the spots you can reach, level by level, and updates while you play. The README.txt inside the zip explains every option, the shop and the tracker.

The logic (what you need to reach each spot and door) gets better as players report things, and you get the newest when you update the randomizer. Seeds you already have keep the logic they were made with. The Logic setting at the top of the New seed page decides how hard a seed can be. Casual is the default and only asks for what the normal game teaches you, and Normal, Advanced and Extreme ask for more. A share code only works when both players have the same version and the same logic.

Duskfade can also be played in an [Archipelago](https://archipelago.gg) multiworld. Get duskfade.apworld from the same release, add it to Archipelago 0.6.8 or newer, and connect from the Randomizer page. The README.txt has the steps.

## Reporting a problem

Open an [issue](../../issues/new/choose) and pick the kind that fits. These help the most:

- the **share code** of your seed (click it at the top of the Randomizer page to copy it, or pause the game and pick RANDOMIZER)
- the randomizer version (in the zip's name) and what you were doing when it went wrong
- `randomizer.log` from the DuskfadeRandomizer folder inside the game folder, for crashes and anything that didn't work

If a seed expected you to reach a spot you couldn't, or you reached something with a trick, a glitch or by going out of bounds, the Logic Report shortcut makes a file of what you reached in that seed. Tag what needed a trick, save it, and attach the file to a Logic report issue. Your tracker marks go along too, so places you got stuck can become rules for future seeds.

## Credits

Duskfade is made by its developers; this is a fan project and not affiliated with them. You need your own copy of the game on Steam. UE4SS is made by the UE4SS team and is included under its MIT license.
