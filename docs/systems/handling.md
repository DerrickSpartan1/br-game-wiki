# Handling

How fast a gun comes out, aims, reloads, and moves, and how much it spreads and sways. Gun handling should feel as close to PUBG's as we can get (owner, 2026-11-22), so the first pass below uses PUBG's numbers wherever PUBG has them. Our own picks fill only what PUBG's data doesn't cover, such as ADS times and LMG speed, ordered by [Roles by category](ttk.md#roles-by-category). Everything here gets tuned in play testing.

PUBG never published these values. The numbers below come from data-mined community tables, so treat them as close, not exact. Spread and sway are in PUBG's own units, so read them as ratios between guns.

## First pass

Per category. Each version uses its category's numbers until play testing says otherwise; heavier and longer versions may later get slower ADS inside their category.

| Category | Hip spread (PUBG units) | Ready time | ADS time | Sprint speed | Basis |
| --- | --- | --- | --- | --- | --- |
| Pistols / 3rd slot | 3 | 0.5 s | 0.15 s | 6.3 m/s | P1911 spread; PUBG's ready time |
| SMGs | 4.5 | 0.5 s | 0.20 s | 6.15 m/s | Vector, Tommy Gun, and Uzi spread; PUBG's ready time and SMG speed |
| Shotguns | Pellets: 5.5 | 0.5 s | 0.25 s | 5.9 m/s | S1897 pellet spread; PUBG's shotgun speed |
| Assault rifles | 4 (5.56mm and smaller), 6 (7.62×39mm and bigger) | 0.5 s | 0.25 s | 6.0 m/s | M416 and AKM; the M416's ready time (the AKM's is 0.4 s) and PUBG's rifle speed |
| Battle rifles & DMRs | 7 | 0.4 s | 0.30 s | 6.0 m/s | SKS and Mk14; their 0.4 s ready time and PUBG's DMR speed |
| LMGs | 8 | 0.5 s | 0.40 s | 5.85 m/s | M249 spread and ready time (the DP-28's is 0.4 s); slowest ADS and speed, per their role (PUBG doesn't list LMG speed) |
| Snipers | 8 | 0.5 s | 0.35 s | 6.0 m/s | Kar98k; PUBG's sniper speed |

- **Hip spread** is multiplied by stance and movement, like PUBG: crouched 0.5, prone 0.2, walking 2, running 5, jumping 15. ADS spread is tiny on every gun, as in PUBG.
- **Ready time** is the time from pressing the slot key until the gun can fire. PUBG's ready delay was 0.4 s for the AKM, Groza, SKS, Mk14, and DP-28 and 0.5 s for everything else in the table, pistols included.
- **ADS time** isn't in PUBG's data. These are our picks, ordered by the roles: pistols and SMGs fastest, LMGs slowest.
- **Sprint speed** is with that gun in hand, before [armor](armor.md#vests) slowdown. Running, walking, crouching, and crawling scale the same way as PUBG's (table below).
- **Recoil** stays random every shot ([Rules](../rules.md)); each gun's climb and drift come later, gun by gun. There's no settling back after a burst, and kicks are strong, like PUBG (owner, 2026-11-25, [Rules](../rules.md)).
- **Steady fire rate (owner OK'd, 2026-12-17):** full auto fires at the gun's own RPM at any frame rate. Each shot is timed from when the last one was due, not from the frame it happened to fire on, so a slow frame doesn't slow the gun. The test: 10 seconds of full auto at 30, 60, and 144 FPS each fire the number of rounds the RPM says, within one.

### Weapon sway

The owner's picks (2026-11-22), from PUBG's 2017–2018 sway:

- **Aiming down sights:** always a little sway, more with more zoom, like PUBG.
- **Holding your breath:** Shift steadies the aim, like PUBG, and also zooms red dots and holo sights slightly. A breath gauge drains while you hold it; once it's empty, it takes 5 seconds to refill.
- **Stance and moving:** crouching and going prone steady the aim; moving makes it worse.
- **At the hip:** a little visible sway too, unlike PUBG, on top of the hip spread.
- **Attachments:** the tactical stock cuts sway 10% and the cheek pad 15% ([Attachment effects](attachments.md#effects-first-pass-from-pubg)).
- **Amounts** per category are TBD.

### Reload times

By reload style, the same styles the animations use ([Reload styles](../planning/art-and-sound.md#reload-styles)). "With rounds left" is a reload that tops off; "From empty" also works the bolt or charging handle.

| Reload | With rounds left | From empty | Basis |
| --- | --- | --- | --- |
| `box mag` | 2.2 s | 2.9 s | AKM (M416 2.1 s, SLR 3.7 s from empty) |
| `grip mag` | 1.8 s | 2.1 s | P1911; grip-mag SMGs and machine pistols take the Uzi's 2.5 s and 3.1 s |
| `bullpup mag` | 3.0 s | 3.7 s | AUG and QBZ |
| `side mag` | 2.5 s | 3.1 s | Our pick, like the Uzi |
| `top mag` | 2.8 s | 3.5 s | Our pick, between a box mag and a pan |
| `pan` | 4.5 s | 5.5 s | DP-28 |
| `belt` | 8.2 s | Same | M249's full reload; every belt reload is the full one, rounds left or not (owner, 2026-11-22) |
| `tube` | 0.7 s per shell | Same | S1897 |
| `stripper clip` | 0.75 s per round | 4.0 s for a full clip | Kar98k (its first round takes 1.7 s) |
| `single rounds` | 0.75 s per round | Same | Kar98k's one-round load |
| `en bloc` | Can't top off | 2.5 s | Our pick |
| `break action` | 3.0 s | 3.0 s | S686 |
| `single shot` | — | 3.0 s | Our pick |
| `revolver` | 0.75 s per round | Same | One round at a time (owner, 2026-11-22), like the Kar98k's one-round load. A [speed loader](attachments.md) fills every chamber at once in 3.2 s, PUBG's R45 reload |

PUBG's quickdraw mags and shotgun bullet loops cut reload time by 30%, a starting point for the quick mag tiers ([Attachments](attachments.md)).

### Staged reloads

A reload keeps its progress (owner, 2026-11-22). Each reload is split into stages, and a cancelled reload saves the last stage it finished, on the gun itself. The next reload picks up from there instead of starting over. If the old mag is already out, the gun stays without a mag until you finish. First pass (our pick):

| Reload style | Stages, with each one's share of the reload time | Can it fire between stages? |
| --- | --- | --- |
| `box mag`, `grip mag`, `bullpup mag`, `side mag`, `top mag`, `pan` | Old mag out (40%), new mag in (60%). From empty: old mag out (30%), new mag in (45%), bolt or charging handle (25%) | With the mag out, only a round already in the chamber fires. Open-bolt guns have none, so they can't |
| `belt` | Always the full reload (owner, 2026-11-22): cover up and old belt out (40%), new belt in and cover down (45%), charging the gun (15%), with rounds left or not | No, while the cover is up |
| `tube`, `single rounds` | Each round is its own stage, as now | Yes; the first click stops the reload, the next one fires |
| `stripper clip` | A full clip from empty is one stage; topping off is one round at a time | Yes, between rounds |
| `en bloc` | Partial clip out (35%), new clip in (65%). It can't be topped off ([Rules](../rules.md#en-bloc-clips)) | No, with the clip out |
| `break action`, `single shot` | Open and empties out (35%), new rounds in (45%), closed (20%) | No, while it's open |
| `revolver` | One round at a time (owner, 2026-11-22): cylinder out or loading gate open, with the empties out; then each round is its own stage; then closed. With a [speed loader](attachments.md): cylinder out and empties out (35%), every round in at once (50%), closed (15%) | No, while the cylinder is out or the gate is open |

- **When a reload counts (owner, 2026-11-22):** once the new mag, belt, or clip seats, like PUBG. A short back-to-ready stage follows, which can be cancelled for free.
- **Mags and belts (owner, 2026-11-22):** a mag-fed gun does the full reload only when its chamber is empty; otherwise it just changes mags. A belt-fed gun always does the full reload. An open-bolt mag gun never has a round chambered, but its bolt stays back while it has rounds, so with rounds left it just changes mags; the full reload with the charge is only from empty.
- **Revolver timing (owner OK'd, 2026-11-24):** a swing-out cylinder takes 0.6 s to open and dump the empties and 0.3 s to close. A gate-loaded revolver takes 0.3 s to open the gate, 0.4 s to push out each spent case, and 0.2 s to close. Each round loads in 0.75 s. Pressing fire partway through stops the load and closes the cylinder or gate; the next click fires.
- **Where pulled rounds go:** like PUBG, back to the backpack as loose rounds when the old mag or belt comes out, since mags aren't items ([Ammo](ammo.md#how-ammo-and-reloading-work)).
- **The old mag drops (owner, 2026-11-22):** the empty or partial mag falls to the ground and disappears after about 10 seconds. It's only for looks, so other players see the reload; you can't pick it up. Spent casings also stay on the ground about 10 seconds.
- **Stopping a one-at-a-time reload (owner, 2026-11-24):** "when you click to stop the reload, that should stop it but you need another click to actually shoot." The first click only stops the load, keeping the rounds already in; the gun fires on the next click. The same goes for tubes, single-round mags, stripper-clip top-offs, and revolvers. A round that's partway in doesn't finish: stopping goes back to the last saved step, the last round fully loaded or the last step of a mag change (owner, 2026-11-24: "if youre part way through it defaults to the last saved reload whether that be the last buller or srep in reloading a mag").
- **What cancels a reload:** switching weapons, sprinting, holding X for melee or tapping it for a quick hit, getting knocked, vaulting or climbing, getting in a vehicle, starting a heal, and dropping the gun. Pressing fire only stops one-at-a-time loads ([Reloads work like PUBG](#reload-times)).
- **Aiming and reloads (our pick, 2026-12-15, from the lead's question 89):** like PUBG, starting a reload drops you out of aiming down the sights, and holding or pressing aim does nothing until the reload ends or is stopped; then aim works again (holding it aims at once). This is from how PUBG plays; no written source was found, so the owner checks it by feel in the next playtest. Details (our picks, 2026-12-15, the lead's questions 92 to 94, also checked by feel): on pump shotguns and revolvers, aim works again once the last round is in (or a fire click stops the load), while the action or cylinder is still closing, and the gun fires only once it has closed; the sights drop when the reload starts on screen, about one round trip after pressing reload, so they never drop for a reload the server refuses; and holding aim through a reload, the free-look key looks around, then the view snaps back to the gun and aims again when the reload ends.
- **The saved stage stays with the gun:** a gun dropped with its mag out lies on the ground with no mag, and whoever picks it up starts from "new mag in."
- **The HUD** shows a gun with no mag as the chambered round only, like 0+1.
- **Mag plus the chambered round (owner, 2026-11-23):** the HUD shows the rounds in the mag plus the chambered one, like 29+1. A closed-bolt gun that takes a detachable mag holds one more than its mag, like a real one. From empty, charging the gun moves a round from the full mag into the chamber, so a full M4 is 29+1, 30 in all. A reload with a round still chambered just changes mags and keeps that round, so it comes to 30+1, 31 in all, and the extra round comes from the backpack. Mag attachments work the same way, like 40+1. Which guns (our pick): the `box mag`, `grip mag`, `bullpup mag`, `side mag`, and `top mag` reload styles, and `pan` on closed-bolt guns. Not open-bolt guns, which never have a chambered round, so their HUD shows the mag alone, like 30. Not belts either, since a belt reload is always the full one. En bloc, stripper-clip, single-round, tube, revolver, and break-action guns already count everything the gun holds in their Mag column (tubes as 5+1).

## PUBG's numbers

### Spread, sway, and delays

From the community table on the PUBG fandom wiki, from PUBG's early release.

| Gun | Class | Hip spread | Aim | ADS | Bloom per shot | Sway (pitch, yaw) | Pickup delay | Ready delay |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| P92 | Pistol | 2.5 | 0.20 | 0.05 | 10 | 2, 15 | 150 ms | 500 ms |
| P1911 | Pistol | 3 | 0.20 | 0.05 | 10 | 2, 15 | 150 ms | 500 ms |
| R1895 | Pistol | 3.5 | 0.20 | 0.05 | 20 | 2, 15 | 150 ms | 500 ms |
| Micro Uzi | SMG | 4.5 | 0.10 | 0.04 | 17 | 1, 1 | 150 ms | 500 ms |
| Vector | SMG | 4.5 | 0.14 | 0.05 | 10 | 1, 1 | 150 ms | 500 ms |
| Tommy Gun | SMG | 4.5 | 0.14 | 0.05 | 10 | 1, 1 | 150 ms | 500 ms |
| UMP45 | SMG | 5.5 | 0.20 | 0.05 | 20 | 2, 10 | 150 ms | 500 ms |
| S686 | Shotgun | 5 | 0.10 | 0.75 | 0 | 1, 1 | 150 ms | 500 ms |
| S1897 | Shotgun | 5.5 | 0.05 | 0.25 | 0 | 1, 1 | 150 ms | 500 ms |
| S12K | Shotgun | 6 | 0.05 | 0.03 | 0 | 1, 1 | 150 ms | 500 ms |
| M416 | AR | 4 | 0.14 | 0.02 | 8.5 | 1, 1 | 150 ms | 500 ms |
| SCAR-L | AR | 4 | 0.13 | 0.02 | 9 | 1, 1 | 150 ms | 500 ms |
| M16A4 | AR | 5 | 0.15 | 0.02 | 8.5 | 1, 1 | 150 ms | 500 ms |
| AKM | AR | 6 | 0.15 | 0.025 | 9 | 1, 1 | 150 ms | 400 ms |
| Groza | AR | 6 | 0.15 | 0.025 | 9 | 1, 1 | 150 ms | 400 ms |
| Mini 14 | DMR | 5 | 0.15 | 0.02 | 8.5 | 1, 1 | 150 ms | 500 ms |
| SKS | DMR | 7 | 0.15 | 0.01 | 9 | 1, 1 | 150 ms | 400 ms |
| Mk14 EBR | DMR | 7 | 0.15 | 0.01 | 9 | 1, 1 | 150 ms | 400 ms |
| DP-28 | LMG | 6 | 0.15 | 0.025 | 9 | 1, 1 | 150 ms | 400 ms |
| M249 | LMG | 8 | 0.15 | 0.05 | 10 | 1, 10 | 150 ms | 500 ms |
| Kar98k | Sniper | 8 | 0.10 | 0.007 | 13.5 | 1, 1 | 150 ms | 500 ms |
| AWM | Sniper | 7.5 | 0.40 | 0.004 | 12.5 | 1, 1 | 150 ms | 500 ms |

- **Aim and ADS** multiply the hip spread: holding aim (PUBG's third-person over-the-shoulder aim) and aiming down sights. An M416's ADS spread is 4 × 0.02.
- **Stance and movement** multiply it again: crouched 0.5, prone 0.2, walking 2, running 5, jumping 15. Sway is cut the same way crouched (0.5) and prone (0.2), and moving raises it by 1.5 (the M249's by 2).
- **Pickup delay** was 150 ms in this table and 200 to 250 ms in later data.

### Reloads

From pubgmap.io's data (PUBG version 5.0, 2019). "Tactical" is with rounds left; "empty" includes working the bolt.

| Gun | Class | Tactical | Empty |
| --- | --- | --- | --- |
| P92, P18C | Pistol | 1.7 s | 2.0 s |
| P1911 | Pistol | 1.8 s | 2.1 s |
| R45 | Pistol | 3.2 s | 3.2 s |
| R1895 | Pistol | 0.75 s per round | — |
| Vector | SMG | 2.1 s | 2.2 s |
| Micro Uzi | SMG | 2.5 s | 3.1 s |
| UMP | SMG | 2.55 s | 3.1 s |
| Tommy Gun | SMG | 2.85 s | 3.45 s |
| S1897 | Shotgun | 0.715 s per shell | — |
| S686 | Shotgun | 3.0 s | 3.0 s |
| S12K | Shotgun | 2.4 s | 3.0 s |
| M416, SCAR-L | AR | 1.9 s | 2.1 s, 2.2 s |
| M16A4 | AR | 1.9 s | 2.2 s |
| AKM, Beryl | AR | 2.25 s | 2.9 s |
| Groza | AR | 2.25 s | 3.0 s |
| AUG, QBZ | AR | 3.0 s | 3.67 s |
| Mini 14 | DMR | 2.7 s | 3.6 s |
| SKS | DMR | 2.35 s | 2.9 s |
| SLR, Mk14 EBR | DMR | 2.78 s | 3.68 s |
| DP-28 | LMG | 4.5 s | 5.5 s |
| M249 | LMG | 7.1 s | 8.2 s |
| M24 | Sniper | 1.8 s | 4.2 s |
| AWM | Sniper | 2.3 s | 4.6 s |
| Kar98k | Sniper | 0.75 s per round (1.69 s for the first) | 4.0 s for a full clip |

### Movement

PUBG's speeds by stance, and by what's in your hands while sprinting. Checked against PUBG again (owner asked, 2026-11-24): these are PUBG's own numbers, in meters a second ([PUBG Wiki: Movement Speed](https://pubg.wiki.gg/wiki/Movement_Speed), [Samurai Gamers: Movement speed](https://samurai-gamers.com/playerunknowns-battlegrounds-pubg/movement-speed/)). Run is the normal speed with no key held; Shift sprints and Ctrl walks. Crawl is prone. Throwables in hand sprint at 6.29 m/s. The stance table is the one to read for the character's speeds.

| Stance | Speed |
| --- | --- |
| Sprint | 6.3 m/s |
| Crouched sprint | 4.8 m/s |
| Run | 4.7 m/s |
| Crouched run | 3.4 m/s |
| Walk | 1.7 m/s |
| Crouched walk | 1.3 m/s |
| Crawl | 1.2 m/s |
| Swim | 2.9 m/s |

| In hand | Speed |
| --- | --- |
| Pistol | 6.32 m/s |
| Unarmed or melee | 6.3 m/s |
| SMG | 6.15 m/s |
| Rifle | 6.01 m/s |
| Sniper or DMR | 5.99 m/s |
| Shotgun | 5.91 m/s |

#### Measured from PUBG footage

The lead measured PUBG's movement frame by frame from Training Mode recordings (2026-11-25), at 30 fps against the range's 50 m distance markers. These are feel targets to tune toward, not exact values. The lead's full write-up is `Docs/Movement/pubg-movement-reference.md` in the game repo, with the raw data in `reference/movement/` (both not committed yet, and they stay in the private game repo, since the raw data comes from PUBG footage).

| Mode | Measured | Published (table above) | Measured × jog |
| --- | --- | --- | --- |
| Sprint, unarmed | 6.5 m/s | 6.3 m/s | 1.34 |
| Sprint, M4 | 6.1 m/s | 6.01 m/s (rifle) | 1.27 |
| Jog (run) | 4.84 m/s | 4.7 m/s | 1.00 |
| Crouch | 3.45 m/s | 3.4 m/s | 0.71 |
| Walk | 1.77 m/s | 1.7 m/s | 0.37 |
| Prone | 1.2 m/s | 1.2 m/s | 0.25 |

The two agree within about 3%; the footage reads a little faster at sprint and jog. The game keeps the published table (owner, 2026-11-25: "okay if our numbers are right good. i am trying to recreate the feel"). Two separate sources agreeing that closely says the numbers are right, and 30 fps footage can't split a few percent. The goal is PUBG's feel, recreated from the outside, without decompiling the game (owner, 2026-11-25; [Legal review](../planning/legal-review.md#pubg-look-and-feel)), so playtests tune toward it, and the footage covers everything the published numbers don't:

- **Speeding up and stopping:** about 0.4 s to full sprint. Stopping from a sprint takes about 0.5 s, with a lean-back braking animation. Walking starts and stops instantly.
- **Stance changes:** standing to crouched takes about 0.4 s each way; crouched to prone about 0.7 s each way, so going prone is a commitment. The first-person camera glides between heights rather than snapping.
- **Jumps:** a standing jump is a small hop, about 0.2 m high and 0.4 s in the air. A sprint jump is about 0.45 m high and 0.6 s in the air. Both are much lower than Unreal's default jump (about 0.9 m), so vaulting is the main way over things.
- **Vaults and climbs:**

    | Obstacle | Time |
    | --- | --- |
    | Low wall | About 0.5 s, keeping your momentum |
    | Window | About 0.6 s |
    | Medium wall | About 0.65 s |
    | High wall | About 2.1 s (pull up 0.6 s, climb onto the top 0.7 s, drop and land 0.8 s), with no way to act during it |

- **Lean:** about 0.25 to 0.3 s each way. In first person it's mostly a sideways slide of the camera, with little tilt.
    - **In the game (our pick, 2026-12-02):** 0.28 s each way and about 3 degrees of tilt, both placeholders to tune by eye. The sideways slide stays at 32 cm.
    - **Everyone sees the lean (our pick, 2026-12-02):** the body, the gun, and the hit zones lean with the view, on every player's screen and on the server, and the server's hit rewind includes the lean. So nobody can shoot from a spot where nothing of them shows.
    - **Walls (our pick, 2026-12-02):** a lean stops where the head would come within 10 cm of a wall. The body, hit zones, and bullet start use that same shortened lean, and the server checks it.
- **Not measured yet:** walking while aiming down sights, strafing and backpedaling speeds, other weapon types, first-person camera heights, and fall damage.
- **Starting values in Unreal:** the published speeds: jog 470 cm/s, sprint 630 unarmed (each gun's sprint speed from the category table), walk 170, crouch 340, prone 120. From the footage: a jump of about 300 cm/s upward, and sprint braking tuned so a full sprint stops in about 0.5 s. The lead's measured speeds (jog 484, sprint ×1.34 unarmed and ×1.27 with a rifle, walk 177, crouch 345) stay in its write-up for comparison.

#### Ladders

The owner picked ladder climbing now (2026-12-02, [round 16](../planning/picks-archive.md#round-16-2026-12-02)), without full animation yet ("We dont need to fully animate it yet"). Where they are: [Towns and buildings](maps.md#towns-and-buildings). How they work, our pick:

- **Getting on:** walk into the ladder's foot or top and press F. Your gun or melee goes away while you climb.
- **Climbing:** W up and S down at about 1.5 m/s, about the pace of a roof-hatch ladder in real life. You can look around but can't shoot, heal, or use items.
- **Getting off:** climbing past the top steps you onto the floor or roof; jump lets go and drops you, with [fall damage](#fall-damage) from the height.
- **Sharing and turning (our pick, 2026-12-02, from the lead's questions):** two people can be on one ladder, but can't pass each other. Pressing F at the top while facing away turns you around first. F stops a reload (keeping its progress) or a heal. Every pack climbs at the same speed.
- **Getting on and off, details (our pick, 2026-12-10, from the lead's questions):** at the foot you must face the ladder to get on; at the top F works facing any way (you turn round first, as above). The gun or melee you held comes back when you step off. Looking around on a ladder stops at the [free look](gameplay.md#first-person) range, 100° each side, the same as on the ground.
- **More details (our pick, 2026-12-11, from the lead's questions):** at the foot you count as facing the ladder within 90° of it (a placeholder to tune in playtests). A third climber is refused with a short message. Jump lets go with a small push away from the ladder. At the top you step about 80 cm onto the floor or roof. In first person your hands hang in front of you until real climbing animations exist (the owner's "no full animation yet"). The real model is in (2026-12-15, lead): steel rails and rungs with loop handholds over the top, on both range towers; every part stops bullets and sight. Its width, first rung, colour and top wait on the owner's eye (To-do, You: decisions).
- **Rain, a blocked top, and the inventory (our pick, 2026-12-11, from the lead's questions):** rain cuts how far others hear rung steps by the same 25% as [footsteps](match-flow.md#weather). If someone stands where you'd step off at the top, you wait on the top rung until they move; S goes back down and jump lets go, and nobody gets pushed. The inventory screen opens on a ladder: dropping things and moving attachments work, and picking up is refused with a short message, since you can't use items while climbing.
- **Risk:** you can be shot the whole way, and knocked players fall off.
- **Look for now:** a placeholder climbing pose that moves up and down, with no hand-over-hand animation yet; footsteps on the rungs use the metal footstep set.

#### Fall damage

Our pick (2026-12-02, from the lead's question), OK'd by the owner on the [round 17 picks page](../planning/picks-archive.md#rounds-17-and-18-2026-12-10) (2026-12-10). We found no published PUBG numbers, so these are starting values to tune in playtests.

- **Damage:** nothing up to 4 m, then 8 health for each meter past that. A jump from a second-floor window is free, and 16.5 m kills from full health.

    | Fall | Damage |
    | --- | --- |
    | 4 m or less | 0 |
    | 6 m | 16 |
    | 8 m | 32 |
    | 10 m | 48 |
    | 13 m | 72 |
    | 16.5 m or more | 100 |

- **Height:** from the highest point of the fall down to where you land, so a jump counts from its top. The server works it out.
- **Armor:** vests and helmets don't help.
- **Running out of health:** solo, you die. In a squad you're knocked down under the usual [knockdown rules](gameplay.md#knockdowns-revives).
- **Knocked high up (our pick, 2026-12-11, from the lead's question):** a player knocked on a ladder or a roof edge falls and takes fall damage on their knocked health, so a fall of 16.5 m or more finishes them. The kill goes to whoever knocked them, as when a knocked player bleeds out ([Knockdowns](gameplay.md#knockdowns-revives)).
- **No damage:** landing in water over your head (water deeper than your standing height, our pick, 2026-12-10, from the lead's question), landing under an open canopy, or the drop built into a vault or climb (the short step down on the far side of a wall; vaulting a [handrail](maps.md#towns-and-buildings) over a stairwell is an ordinary fall). Landing from the plane without a chute keeps its [own rule](match-flow.md#parachutes).

Sources: [PUBG fandom wiki: Weapon stats](https://pubg.fandom.com/wiki/Weapon_Stats_for_PLAYERUNKNOWN%27s_BATTLEGROUNDS) · [PUBG Map: Rifles](https://pubgmap.io/weapons/rifles.html) · [PUBG Map: SMGs](https://pubgmap.io/weapons/smg.html) · [PUBG Map: DMRs](https://pubgmap.io/weapons/dmr.html) · [PUBG Map: Sniper rifles](https://pubgmap.io/weapons/sniper.html) · [PUBG Map: Pistols](https://pubgmap.io/weapons/pistols.html) · [PUBG Map: Shotguns](https://pubgmap.io/weapons/shotguns.html) · [PUBG Map: LMGs](https://pubgmap.io/weapons/lmg.html) · [PUBG Wiki: Kar98k](https://pubg.wiki.gg/wiki/Kar98K) · [PUBG Wiki: M249](https://pubg.wiki.gg/wiki/M249) · [PUBG Wiki: Movement speed](https://pubg.wiki.gg/wiki/Movement_Speed) · [Samurai Gamers: PUBG shotguns](https://samurai-gamers.com/playerunknowns-battlegrounds-pubg/shotgun-stats-guide/)
