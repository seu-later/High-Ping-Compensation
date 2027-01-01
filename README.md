# High Ping Compensation

You grapple across a gap, land on the other side and suddenly you're back over the hole. Or you dodge a Grunt, get a few steps away and hear the bite land anyway.

I made this for Deep Rock Galactic players who regularly get **200+ ms** when playing with friends. It can't lower your ping. The idea is to give you a little more room to dodge, land shots and get around the caves when the host is half a world away.

**[Download 0.8.0 Beta](https://github.com/seu-later/High-Ping-Compensation/releases/tag/v0.8.0)** · [Report a problem](https://github.com/seu-later/High-Ping-Compensation/issues)

Under **Assets**, grab `HighPingCompensation-0.8.0-Beta.zip`. The two downloads labelled *Source code* only contain this page.

**0.8.0 is a test build for Windows, Steam build 27475788.** It passed offline checks. I still need multiplayer feedback, especially from groups playing at 250–400 ms or higher. Back up your save and try a private lobby first. The native mod can crash the game.

## What's new in 0.8.0?

**If your group plays across continents, try installing it on the host first.** Everyone else can join with vanilla DRG. I'd love to hear how it feels from the other side of the world.

- More melee hits and some Shellback, Trawler and drone collisions now give you time to get clear before damage lands.
- If the mod predicts you dodged a grab, it briefly blocks the same grab from catching you on an immediate retry.
- The host can recheck missed shots even if you covered more ground while strafing. Longer moves need three views of the shot to agree on what you hit.
- At 250+ ms the host can acknowledge movement sooner. Trusted mode also gives a little extra time after ping spikes.
- The host takes smaller steps when simulating axes, platforms, shields and EPC shots in flight. It also requests earlier updates when you swap weapons, reload, throw something, climb a ledge or use an object.

## Who needs to install it?

**If you're joining a game**, you can use it even if the host has no mods. It tries to soften small snapbacks, catch Scout grapple pullbacks and give some missed bullets a second check. It also adjusts how enemies, EPC shots, axes, platforms and shields move on your screen. The host still decides whether a shot does damage or a platform sticks.

**If you're hosting**, your friends can join without installing anything. This is the setup you want if they're getting bitten after dodging or struggling to pop a charged EPC shot. At 200+ ms the host can give them up to half a second to get clear of certain melee hits, blasts and projectiles. It can also check missed bullets against earlier enemy positions and give Drillers a little more leeway with Thin Containment Field (TCF).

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
| Grace Window | Full | F7 | Gives eligible players at 200+ ms up to 500 ms to dodge. Adaptive scales with ping, giving 250 ms at 200 ms. |
| Bullet Rewind | Full RTT | F5 | The host looks back by the player's ping, up to 500 ms. Try Half RTT if shots seem to land when they shouldn't. |
| EPC / TCF | On | F9 | Helps the host catch a normal EPC shot crossing a charged one. |
| Paired Timing | Off | F4 | The host and joining player can opt in to share shot timing and aim coordinates for more precise bullet checks. Experimental. |
| Report | — | F10 | Saves a status report so you can check what's running. |

If you're still getting pulled back after grappling or dashing, ask your host to try **Trusted** with friends. It relaxes movement checks, so players may disagree about where someone is. Switch back to Balanced if that happens.

If you try **Paired Timing**, keep Bullet Rewind on Full RTT and have both the host and the joining player press F4 once. Try one change at a time so you can tell what helped.

Settings reset when you restart the game. Custom keybinds saved in Mod Hub carry over.

## What can still go wrong?

Big snapbacks and packet loss can still happen. Some hits may register incorrectly. The first grab can still catch you. Knockback can happen immediately, and some boss attacks and environmental hazards have no grace window. If you stay in range, a delayed hit can still land.

TCF assistance needs the mod on the host. For destroying incoming projectiles with drills, you'll still need **Drill Projectile Fix** separately.

## How do I know it's running?

A few seconds into a mission, press **F10**. Open this folder inside your DRG installation.

```text
FSD/Saved/SaveGames/Mods/LagAssist/
```

Check that `status.json` and `native.json` both have a recent timestamp and show version `0.8.0`. In `native.json`, look for `"status": "installed"` and `"enabled": true`. If either file is missing or out of date, check the MintCat settings above and restart the game.

If you [report a problem](https://github.com/seu-later/High-Ping-Compensation/issues), tell me your ping, class, who had the mod installed and what happened. For missed shots, include the weapon and overclock. If you can reproduce it with the mod disabled too, that's useful to know.
