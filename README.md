# High Ping Compensation

You grapple across a gap, land on the other side and suddenly you're back over the hole. Or you dodge a Grunt, get a few steps away and hear the bite land anyway.

I made this for Deep Rock Galactic players who regularly get **200+ ms** when playing with friends. It can't lower your ping. The idea is to give you a little more room to dodge, land shots and get around the caves when the host is half a world away.

**[Download 0.13.0 Beta](https://github.com/seu-later/High-Ping-Compensation/releases/tag/v0.13.0)** · [Report a problem](https://github.com/seu-later/High-Ping-Compensation/issues)

Under **Assets**, grab `HighPingCompensation-0.13.0-Beta.zip`. The two downloads labelled *Source code* only contain this page.

**0.13.0 is a test build for Windows, Steam build 27475788.** It passed offline checks. I still need multiplayer feedback, especially from groups playing at 250–400 ms or higher. Back up your save and try a private lobby first. The native mod can crash the game.

## What's new in 0.13.0?

**Only the host needs the update.** Friends can join with vanilla DRG.

- **Late grabs.** If you were already moving when you got caught, a Dash that reaches the host a little late can still get you out. A teammate stunning the grabber can also free you. This only works on supported grabs that just connected.
- **Status effects.** Dodge a hit and you can avoid the slow, web or shock that came with it. Leaving certain radiation, fungus and hot rock hazards quickly can spare you the first tick.
- **Boss hits and knockback.** Added checks for Caretaker blasts and electric attacks. If the host checks a launch a little late, it can look back at where you were when the window closed.
- **Dodging on uneven ping.** A sharp change of direction can count as a dodge. Full Grace also gives you a bit more time when your ping keeps jumping.

This includes the changes since 0.11.0. At 300 ping, try a late Dash and then let the same enemy grab you while standing still. Let me know if you get free both times or if the enemy gets stuck.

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
| Generous Dodges | On | - | Checks for a jump or fast movement during the dodge window. Turn it off to compare with the usual range checks. |
| Maximum Grace | 750 ms | - | Caps the dodge window for each player. You can lower it to 250 ms in 50 ms steps. |
| Grab Compensation | On | - | Gives you time to escape supported grabs before they connect and a short chance to escape just after. |
| Knockback | On | - | Holds supported launches and knockback so you can dodge them along with the hit. |
| Boss Compensation | On | - | Adds checks for supported slams, burrow attacks, waves, sprays and ground hazards. |
| Stingtail Assistance | On | - | Checks for a sidestep before launch on the host and helps with pulls on a modded client. |
| Bullet Rewind | Full RTT | F5 | The host looks back by the player's ping, up to 500 ms. Try Half RTT if shots seem to land when they shouldn't. |
| EPC / TCF | On | F9 | Helps the host catch a normal EPC shot crossing a charged one. |
| Paired Timing | Off | F4 | The host and joining player can opt in to share shot timing and aim coordinates for more precise bullet checks. Experimental. |
| Report | — | F10 | Saves a status report so you can check what's running. |

If you're still getting pulled back after grappling or dashing, ask your host to try **Trusted** with friends. It relaxes movement checks, so players may disagree about where someone is. Switch back to Balanced if that happens.

Open **Mod Hub > High Ping Compensation** to change a setting or assign a key. A dash means there's no shortcut assigned. **Reset Defaults** restores both settings and keybinds.

If you try **Paired Timing**, leave Bullet Rewind on Full RTT. Both players need to enable Paired Timing. It stays on across restarts until you turn it off or reset the page.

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

These times assume steady ping. Repeated spikes can add up to 100 ms within your Maximum Grace setting.

**Once a grab connects**, the host checks for a late escape for half your ping, up to 250 ms. That's 150 ms at 300 ping or 200 ms at 400 ping. Leave Grab Compensation and Generous Dodges on for the Dash check. Pressing Dash while standing still won't free you.

If hits feel too delayed, the host can try **Adaptive** with F7. You can also lower **Maximum Grace** in Mod Hub. If you used `grace-ms.txt` in 0.9.0, your old cap carries over until you save settings in the new version. Bullet rewind has its own 500 ms limit.

## What can still go wrong?

Big snapbacks and packet loss can still happen. Some hits may register incorrectly. Once the short escape window closes, the mod won't break an existing grab. Ongoing burns and effects the host can't match to a hit may still apply. Some pulls run on the joining player's machine, and separate knockback effects, scripted boss attacks and environmental hazards can still get through.

TCF assistance needs the mod on the host. For destroying incoming projectiles with drills, you'll still need **Drill Projectile Fix** separately.

## How do I know it's running?

A few seconds into a mission, press **F10**. Open this folder inside your DRG installation.

```text
FSD/Saved/SaveGames/Mods/LagAssist/
```

Check that `status.json` and `native.json` both have a recent timestamp and show version `0.13.0`. In `native.json`, look for `"status": "installed"` and `"enabled": true`. If either file is missing or out of date, check the MintCat settings above and restart the game.

For late grabs, check whether `lateGrabEscape` went up on the host. For missed dodges, check `attacks` in the host's `native.json`. Compare the counts before and after the attack. `held` means the host waited, `escaped` includes interrupts, `replayed` means the game got another chance to apply the hit, and `forwarded` means the damage call went straight through. Some attacks never reach these checks.

If you [report a problem](https://github.com/seu-later/High-Ping-Compensation/issues), tell me your ping, class, who had the mod installed and what happened. For missed shots, include the weapon and overclock. If you can reproduce it with the mod disabled too, that's useful to know.
