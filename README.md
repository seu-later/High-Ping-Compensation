# High Ping Compensation

You grapple across a gap, land on the other side and suddenly you're back over the hole. Or you dodge a Grunt, get a few steps away and hear the bite land anyway.

I made this for Deep Rock Galactic players who regularly get **200+ ms** when playing with friends. It can't lower your ping. The idea is to give you a little more room to dodge, land shots and get around the caves when the host is half a world away.

**[Download 0.9.0 Beta](https://github.com/seu-later/High-Ping-Compensation/releases/tag/v0.9.0)** · [Report a problem](https://github.com/seu-later/High-Ping-Compensation/issues)

Under **Assets**, grab `HighPingCompensation-0.9.0-Beta.zip`. The two downloads labelled *Source code* only contain this page.

**0.9.0 is a test build for Windows, Steam build 27475788.** It passed offline checks. I still need multiplayer feedback, especially from groups playing at 250–400 ms or higher. Back up your save and try a private lobby first. The native mod can crash the game.

## What's new in 0.9.0?

Ever sidestepped a Grabber and still ended up halfway across the cave? That's the bit I'm trying to fix in this build.

**Only the host needs to install it for these changes.** Your friends can join with vanilla DRG.

- The host can now wait for a late sidestep before a Cave Leech, Mactera Grabber or tentacle grabs you.
- For supported Trawler, Shellback and drone collisions, getting clear in time can save you from the grab or launch as well as the damage.
- Some attacks now delay knockback along with the hit. If you stay in range, both can still land.

If you're playing at 300–400 ms, try dodging late, then standing still for the same attack. I'd like to know if you get launched after getting clear, or if the enemy misses you when you haven't moved at all.

## Who needs to install it?

**If you're joining a game**, you can use it even if the host has no mods. It tries to soften small snapbacks, catch Scout grapple pullbacks and give some missed bullets a second check. It also adjusts how enemies, EPC shots, axes, platforms and shields move on your screen. The host still decides whether a shot does damage or a platform sticks.

**If you're hosting**, your friends can join without installing anything. This is the setup you want if they're getting bitten after dodging or struggling to pop a charged EPC shot. The host gives high-ping players extra time to get clear of supported melee hits, grabs, blasts and projectiles. It can also check missed bullets against earlier enemy positions and give Drillers a little more leeway with Thin Containment Field (TCF).

**If you both install it**, you get both sets of features. You can also try Paired Timing together. Leave that off for the first mission.

## Installation

1. Disable older versions of High Ping Compensation or LagAssist, Anti-Lag, High Ping Netcode Fixer, patched `Network.pak` and other mods that change movement or hit registration.
2. Import the **whole ZIP** into MintCat. Enable **UE4SS Lite** with **DLL** and **JavaScript** support. Keep the **PAK** enabled too. The PAK alone won't run the compensation.
3. Launch DRG through that MintCat profile and start a mission. You're good to try the defaults. Mod Hub is optional.

To uninstall, disable the ZIP and restart DRG. Avoid unloading the DLL mid-mission.

## What settings should I use?

**Start with the defaults.** You don't need to press any keys to turn the mod on. Use the hotkeys or open High Ping Compensation in Mod Hub to make changes.

| Mod Hub setting | Default | Key | What it does |
| --- | --- | --- | --- |
| Native Compensation | On | F6 | Toggles the DLL on your machine. Movement and EPC have separate controls. |
| Movement | Balanced | F8 | Cycles through Balanced, Trusted and Off. Balanced softens small corrections. |
| Grace Window | Full | F7 | Full uses the times below. Adaptive gives a shorter window at most pings and accounts for recent spikes. |
| Bullet Rewind | Full RTT | F5 | The host looks back by the player's ping, up to 500 ms. Try Half RTT if shots seem to land when they shouldn't. |
| EPC / TCF | On | F9 | Helps the host catch a normal EPC shot crossing a charged one. |
| Paired Timing | Off | F4 | The host and joining player can opt in to share shot timing and aim coordinates for more precise bullet checks. Experimental. |
| Report | — | F10 | Saves a status report so you can check what's running. |

If you're still getting pulled back after grappling or dashing, ask your host to try **Trusted** with friends. It relaxes movement checks, so players may disagree about where someone is. Switch back to Balanced if that happens.

If you try **Paired Timing**, keep Bullet Rewind on Full RTT and have both the host and the joining player press F4 once. Try one change at a time so you can tell what helped.

Feature toggles reset when you restart the game. Custom keybinds saved in Mod Hub carry over.

## How much time do I get to dodge?

The host uses each player's ping separately. These are the default **Full Grace** windows for supported attacks.

| Player ping | Extra time |
| --- | --- |
| Below 160 ms | None |
| 160–199 ms | Half your ping on some attacks |
| 200–299 ms | 500 ms |
| 300–399 ms | 550 ms |
| 400–499 ms | 600 ms |
| 500 ms and up | 650 ms at 500 ping, increasing to 750 ms at 700 ping |

If hits feel too delayed, the host can try **Adaptive** with F7. To set a maximum for either mode, create `FSD/Saved/SaveGames/Mods/LagAssist/grace-ms.txt` on the host, put a single whole number from `250` to `750` in it and restart DRG. Use `500` for the old limit. Bullet rewind has its own 500 ms limit.

## What can still go wrong?

Big snapbacks and packet loss can still happen. Some hits may register incorrectly. The mod can't undo a grab once you're attached. Some pulls run on the joining player's machine, and separate knockback effects, scripted boss attacks and environmental hazards can still get through.

TCF assistance needs the mod on the host. For destroying incoming projectiles with drills, you'll still need **Drill Projectile Fix** separately.

## How do I know it's running?

A few seconds into a mission, press **F10**. Open this folder inside your DRG installation.

```text
FSD/Saved/SaveGames/Mods/LagAssist/
```

Check that `status.json` and `native.json` both have a recent timestamp and show version `0.9.0`. In `native.json`, look for `"status": "installed"` and `"enabled": true`. If either file is missing or out of date, check the MintCat settings above and restart the game.

If you [report a problem](https://github.com/seu-later/High-Ping-Compensation/issues), tell me your ping, class, who had the mod installed and what happened. For missed shots, include the weapon and overclock. If you can reproduce it with the mod disabled too, that's useful to know.
