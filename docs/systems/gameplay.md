# Gameplay and mechanics

Matches favor scavenging and a slower pace over fast action, in a classic battle royale format.

- **Camera:** the game is played in first person, including driving. Parachuting is the only third-person part, except in [casual mode](#casual-mode), where third person is allowed (owner, 2026-11-25).
- **Hit zones:** six zones: head, neck, chest and stomach (one zone), groin, arms, and legs, with no lucky one-shots ([Hit zones](ttk.md#hit-zones)).
- **Handling:** spread, ready and ADS times, reloads, and movement speed per category are on [Handling](handling.md).
- **Healing:** PUBG's healing items and boost bar, with six slots filled by Escape from Tarkov's meds, drinks, and stimulants, each a little better or worse than PUBG's numbers, and one item per slot each match ([Healing](healing.md)).

## HUD and inventory

The layout follows PUBG's from 2017 and 2018, with the game's own look (no PUBG art, icons, or fonts). The mockup is a private Design artifact in the owner's Claude account.

- **Weapon slots:** 1 and 2 hold primaries, 3 is the pistol / 3rd slot ([Rules](../rules.md#3rd-slot)), 4 holds a [class item](class-items.md), and 5 holds a throwable. Melee has its own button instead of a slot.
- **Menus:** laid out like PUBG's, with our own art, the same way as the HUD (owner, 2026-11-22). Your character, with your squad beside you, stands in the middle; tabs run across the top; Play and the mode picker sit top left; friends and invites on the right. Tabs (our pick):
    - **Play:** solo, duo, trio, or quad, the region, and whether to fill the squad with other players. Custom games go here too, with bigger squads.
    - **Wardrobe:** your character, outfit, gun and gear skins, melee weapon, and emotes ([Skins](skins.md)).
    - **Career:** stats, weapon mastery, and good fight thumbs up ([Good fight](#good-fight)).
    - **Replays** ([Death cam and replays](#death-cam-and-replays)).
    - **Settings (owner, 2026-11-22):** Gameplay (the field of view slider, [First person](#first-person)) and Controls first; Graphics and Audio after. Sensitivity works like PUBG's: general, aim, ADS, one per scope from 2x to 15x, and a vertical multiplier. By default each scope's sensitivity scales with its zoom (by the tangent of half its field of view), so every scope feels the same to aim, and its slider adjusts from there (owner OK'd, 2026-12-17). Every key can be rebound. HUD size (owner, 2026-11-23): a slider in Gameplay from 75% to 125%, 100% by default (owner OK'd, 2026-11-24). It scales the compass, health and boost, ammo, slots, minimap, and kill feed together; the crosshair stays the same size.
    - **No store** while the game is private.
- **Accent (owner, 2026-11-24):** field lime (#A8C34B), a military olive bright enough to read on dark panels, for the Play button, the open tab, toggles, selected items, your squad's highlights, and the HUD compass heading. Warnings and damage keep their own red, and no PUBG yellow is left ([PUBG look and feel](../planning/legal-review.md#pubg-look-and-feel)).
- **HUD:** a compass at the top with the heading in the lime accent; players alive and kills at the top right ("1 killed"); an optional network readout at the top left (packets a second and packet loss, like PUBG's; off by default, turned on in Settings; owner, 2026-11-24); the crosshair; health, boost, stance, gear durability, ammo, and fire mode at the bottom center; the five slots as weapon silhouettes beside the minimap at the bottom right.
    - **Boost icons (our pick, OK'd by the owner on the round 12 picks page, 2026-11-25):** the owner asked "we can put those in the ammo bar like pubg? or next to?" Next to it, not inside: the boost bar sits just above the health bar, and the small boost icons (healing and speed) sit in a row just left of the health bar, on the bottom center line with the ammo and fire mode, as PUBG lays them out from its footage. They light up only while that boost is working. The owner judges the spot in the next playtest.
- **Picking up:** look at an item and press F, like PUBG. The prompt names a gun's rolled version, since every gun is one version for the match ([Rules](../rules.md#versions)).
- **Keys:** PUBG's defaults: WASD to move, Shift sprint, Ctrl walk, C crouch, Z prone, Space jump and vault, = auto-run, Alt free look, V perspective, F interact, Tab inventory, left mouse fire, right mouse aim (tap to toggle, hold to hold), R reload, B fire mode, Q and E peek, middle mouse to ping, and 1 to 5 for the slots. The one change is X, which is melee: tap X for a quick melee attack, and hold X to stow your guns and pull out the melee weapon so you run faster ([Melee](#melee)).
- **Reloads keep their progress:** a cancelled reload picks up where it stopped next time, and if the old mag was already out, the gun stays without one until you finish ([Staged reloads](handling.md#staged-reloads)).
- **Safe is for stowing only:** there's no safe on the fire-mode key. A gun goes to safe only when it's stowed, such as when you hold X for melee, and goes back to the last fire mode you picked when you draw it. The draw animation will show the selector coming off safe later (owner, 2026-11-22).
- **Ping:** middle mouse marks enemies, loot, and places for your squad, and means different things depending on what you aim at, like Apex's.
- **Taking damage (owner, 2026-11-24):** the screen shows each hit without hiding the fight. As far as we found, PUBG's 2017–2018 damage effects aren't written down anywhere to copy, so these are ours.
    - **Every hit:** a red tint at the screen's edges comes in at once and fades over half a second. It's stronger the more damage the hit did, so a 5-health tick is a faint blush and a 50-health hit is a strong flash.
    - **Where it came from:** bullets, melee, and explosions also show a short red arc around the crosshair, pointing at the source, for 2 seconds.
    - **Inside the edge:** the edge's own tint stays, and each damage tick makes it swell for about a third of a second and ease back, with a faint red flash and the soft thump on [The edge](../systems/match-flow.md#the-edge-how-it-looks).
    - **Fire and gas:** the same flash on each tick, with an orange flicker while you're burning.
    - **Falls:** the flash, with no arc.
    - **Low health:** under 20 health, a faint red stays at the edges until you heal above it.
    - **A setting:** damage flash strength from 0 to 100% in Settings > Gameplay, for players who find it too much.
- **Camera shake (owner OK'd, 2026-12-17):** shots and explosions shake the view with smooth movement that fades out, never a random jump every frame. It's added to the view last, so it never moves where shots go. A shake strength slider sits in Settings > Gameplay, next to the damage flash's. Near misses still don't shake ([Sound](#sound)).
- **Bright flashes (owner OK'd, 2026-12-17):** bright flashes that fill the screen come no more than 3 times a second, the limit in the web accessibility guidelines ([WCAG 2.3.1](https://www.w3.org/WAI/WCAG22/Understanding/three-flashes-or-below-threshold.html)). It covers the damage flash, lightning, and explosions. A "reduce flashing" option in Settings > Gameplay softens them further.
- **The map (owner asked for it to work like PUBG's, 2026-11-24; details owner OK'd, 2026-11-24):** M opens the full map over the game, which keeps running.
    - **Zoom and pan:** the scroll wheel zooms toward the cursor, from the whole island to about 200 m across the screen. Drag with the left mouse to pan. Space centers it on you.
    - **The grid:** 1 km squares with letters across the top (A to J for Teplov's 10 km) and numbers down the side (1 to 8), so a call like "D5" means one square. Lines every 100 m fade in as you zoom, and a scale bar in the corner shows distance.
    - **Your marker:** right click places your marker, and right click on it or Delete removes it; Insert marks where you're standing. One marker each, in your squad color, like PUBG. Squadmates see it on their map, minimap, and compass with the distance, and as a small marker on screen.
    - **Marker wheel:** hold right click for a wheel of six quick markers (attack, danger, defend, loot, regroup, vehicle), the way PUBG added them later. They replace your one marker.
    - **Route:** Shift and right click add up to five route points, drawn as a line from you through them, for your squad to see. Shift and right click on a point removes it.
    - **What it shows:** the plane's path before and during the jump, the blue and white circles, strike zones, your squad with their numbers and colors, vehicles your squad is in, and every vault once you hold a key (owner OK'd, 2026-11-24). Never enemies, care packages, or loot.
    - **How it looks (from the owner's PUBG screenshot, OK'd by him, 2026-11-24; our own art):** everything outside the edge is washed in see-through teal, so the safe area stands out; the next safe circle is a thin white ring; strike zones are see-through red discs; the plane's path is a thin straight line from a dot where it comes in. Tabs along the top switch between the map and a match log (your kills, knocks, and damage this match, in order). PUBG letters both its grid's columns and rows; ours keeps numbers for the rows, so a call like "D5" can't be misheard.
    - **Colors (our pick, 2026-11-24):** the edge is a solid ring in the wall's bottom teal, the next safe circle a thin white ring, and strike zones red, so none of them look alike ([The edge](match-flow.md#the-edge-how-it-looks)).
    - **Minimap:** bottom right, turned with you, with your squad, markers, circles, and strike zones. N zooms it between about 400 m and 1 km across.
- **Inventory (Tab):** vicinity, backpack, gear (helmet, vest, backpack, and outfit slots for skins), and the weapons with their attachment slots. Hovering a gun shows its version: cartridge, fire modes, rate, and mag. You can still move with it open.

## First person

The view and the way guns are held look like PUBG's first person (owner, 2026-11-22). Two PUBG screenshots are in the game repo at `Art/Reference/FirstPerson/`, for reference only.

- **Hands that move with you (owner, 2026-11-24, like Call of Duty's fists):** empty hands, fists, and melee weapons sit in view and move with your body, the same way a held gun does:
    - **Standing still:** raised near the bottom of the view at chest height, with a slow breathing rise and fall of about 0.5 cm every 4 seconds.
    - **Walking and running:** a figure-eight bob in step with the footsteps: about 1 cm up and down and 0.6 cm side to side when walking, about 2 cm and 1.2 cm at a run.
    - **Sprinting:** the arms pump, swinging forward and back in turn with the strides, and drop a little lower so they don't block the view.
    - **Turning:** the hands lag a little behind the view and catch up in about a tenth of a second, so turning feels heavy, not glued on.
    - **Jumping and landing:** they lift on the jump, float in the air, and dip about 4 cm on landing before settling, more after a long fall.
    - **Crouching and prone:** lower and closer to the body when crouched. Prone, they're out of view while crawling and come up when you stop.
    - **Free look (Alt):** they stay where they are while the view turns.
- **Where the hands sit (owner, 2026-11-24, from playtest round 8):** lower than now, like Call of Duty's unarmed view. The owner is sending a screenshot of where they should be; tune to it when it comes.
    - **Empty hands and fists:** the forearms come in from the bottom corners, with the fists a little above the bottom fifth of the screen, about a hand's width either side of the center. The bottom fifth was the 2026-11-24 number; the owner's round 9 note (2026-11-25, "come up a little bit more") replaces it, and the lead's placement stands until he judges it. Only the fists, wrists, and the watch show; the elbows stay off screen.
    - **Melee weapons:** held in the right hand in the same low spot, with the blade or head angled up and in, so its tip ends about a third of the way up from the bottom, well clear of the crosshair. The left fist stays low on the left.
    - **They follow your view like a held gun (owner):** the hands are fixed to the camera, not to the body, so looking up or down keeps them in the same place on screen, and turning only gives the short lag above. Free look is the one exception.
- **Guns sit lower and further off screen at the hip (owner, 2026-11-24, like PUBG):** see [At the hip](#at-the-hip).
- **Round 9 playtest (owner, 2026-11-25):** the hip gun "needs to come back on screen, just a little bit", the hands "come up a little bit more", and there's less bob when running. The target is a modern M4 hold where you're "just barely able to see the watch". First pass (our pick): the top of the gun about a fifth of the screen's height below the crosshair, not a quarter; the left wrist and the watch's edge just above the bottom of the screen; the running bob halved (about 1 cm up and down, 0.6 cm side to side). The owner's M4 hold references are in the PUBG movement footage the lead recorded (owner, 2026-11-25: "can you grab them from the movement thing? theya re in there"), in the game repo's `reference/movement/` on the owner's PC; the lead pulls the first-person hold frames from it into `Art/Reference/FirstPerson/` and tunes the hold to them. They're PUBG footage, so reference only, kept in the private game repo.

- **Field of view:** a slider from 80 to 103, with 90 as the default, like PUBG's first person. Both are horizontal, measured on a 16:9 screen, so the numbers carry straight over to Unreal's camera. Parachuting is third person, with a fixed view.
- **Eye height (our pick, 2026-11-23):** the first-person camera sits at the player body's eyes, not below them. Pickups and the aim trace from the camera, so you aim from the eyes. The bullet itself starts at the muzzle, always, as in PUBG in 2017, where players found that a rock or car just under the barrel can stop a shot even when the sight sees over it ([Steam: PUBG discussion, July 2017](https://steamcommunity.com/app/578080/discussions/1/2592234299563500586/)). There's no check for point-blank shots: a target closer than the muzzle can be missed, and that's on purpose (owner, 2026-12-02, [round 16](../planning/picks-archive.md#round-16-2026-12-02): "Im okay with close shots missing thats the point of having it come from the barrel you have to make sure you dont hit the thing in front of you"). When the body changes, the camera moves with its eyes and the hip hold is retuned to match.
- **Gun blocking (owner, 2026-12-02):** "Yeah for the muzzle position if things are too close in pubg your gun moved like up or down if its too long stuff like that we would like to include". When the muzzle would go into a wall, a door frame, a tree, or a player standing too close, the gun tips up or down out of the way instead of going through it, the way PUBG's does. Longer guns get blocked sooner, so a long rifle is clumsy in tight rooms and a short gun isn't: a real trade-off. Our pick for how it works:
    - **Which way:** away from what's blocking it: up when the blocker is low (a railing, a car's roof), down when it's at chest height or higher (a wall, a player). The gun eases back level as soon as there's room.
    - **How much (our pick, 2026-12-11, from the lead's question 35):** the gun tips less and pulls back toward you, so part of it always stays on screen in first person, the way PUBG's does, instead of tipping right out of view. The tip angle and pull-back are placeholders, tuned by eye at the playtest.
    - **Shooting:** you can still fire, and the bullet leaves the muzzle where the gun now points, so a blocked gun mostly hits the thing in front of it, like the owner's point-blank rule above. Aiming down sights drops back to the hip while the gun is tipped, by any amount (our pick, 2026-12-11, from the lead's question 41). The tip speed, 80° a second for now, is a placeholder tuned by eye at the playtest (our pick, from question 43). If you hold aim and something blocks only the sights (a beam, a low window top) while the gun at the hip has room, the sights drop back to the hip with the gun held level, so shots still go to the crosshair and no red mark shows (our pick, 2026-12-11, from the lead's question 44: simpler to read). While the sights are dropped that way, you still move at aiming speed and can't sprint, since movement follows the aim key; the sights come back as soon as there's room (our pick, 2026-12-11, from the lead's question 46: simple and steady, no speed flicker walking along a beam).
    - **Seeing it:** a small red mark shows where the barrel's shot would land when that differs from the crosshair, like the red second crosshair PUBG showed within about 1 m of a wall in 2017 ([Steam: PUBG discussion, July 2017](https://steamcommunity.com/app/578080/discussions/1/2217311444320816954)). Our picks (2026-12-11, from the lead's questions 36 and 38): when the barrel's shot would land off screen, the mark sits at the screen edge pointing that way; and it also shows when the gun is level but something just in front of the barrel would take the shot (a rock under the barrel), like PUBG's red crosshair.
    - **Others' view (our pick, 2026-12-11, from the lead's question 37):** in third person another player's gun may touch the wall just before it tips. That's fine for now; tighten it later if it shows in play. The same goes for another player's tipped barrel going into the wall: fine for now, no pulling their gun back yet (our pick, from question 42). That holds even though the gun others see now follows the shot: others see the tip but not the pull-back, kept switchable so it can be turned on if the mismatch shows in play (our pick, 2026-12-15, from the lead's question 48). A pistol's shown gun turns at most 15° (a placeholder) toward where its bullet goes, so against a wall a pistol can look up to about 45° off its shot; that's fine for now (our pick, 2026-12-15, from the lead's question 50).
    - **Thin walls (our pick, 2026-12-02):** if a wall or a closed door is still between the gun's rear (the shoulder at the hip, the cheek when aimed) and the muzzle, the bullet hits that wall or door, never starting on its far side. This doesn't count players, so the point-blank rule above stays. The server checks it. Aimed, the gun is by your face, so you can shoot past a corner with your shoulder behind it; from the hip the same shot hits the corner. That's what you see, so it stays (our pick, 2026-12-11, from the lead's question 39).
    - **How far:** the check runs along the gun's real length from the gun's rear (the shoulder at the hip, the cheek when aimed) to the muzzle, so it follows each family's model.
- **Aiming up and down (our pick, 2026-12-02):** what you see is what you hit.
    - **Standing and crouched:** the upper body, head, arms, and gun tilt with the aim, for everyone who sees the player and on the server. The hit zones tilt with them, and the server's hit rewind includes the tilt. Your own eye follows your head's turn as you look up or down, moving about 10 cm at 60° up or down, and the server works out the eye the same way for every gun, so your aim and your shots match what you see (our pick, 2026-12-15, from the lead's question 101: the game already plays this way; replaces "your own eye stays where it is with a level body"; queued for the owner).
    - **Head and eye stay close:** the tilt is shared along the spine so the head's center stays within about 10 cm of where it is when level (a placeholder to tune). So nobody looks over cover with their head hidden behind it. Aimed down sights, the gun others see uses a cheek weld: the neck and upper back bend so the face meets the sights, which can move the head (and where it can be hit) 19 to 33 cm, most when crouched aiming down (measured on a real server; first reported as about 20 cm). That's allowed only while it brings the head toward the eye the shot comes from, not away from it, and what you see is what you hit; in any pose where it would take the head away from that eye, or if it shows in play, it gets a cap (our pick, 2026-12-15, from the lead's questions 54 and 61; rechecked on the corrected number, and queued for the owner).
    - **Muzzle:** the gun others see points where the shots go. The server still works out the muzzle its own way, not from the animation.
    - **Arms over the face:** aiming steeply up, the raised arms and gun cover the face from the front, so shots from ahead hit the arms. That stays, since what you see is what you hit (our pick, 2026-12-15, from the lead's question 49); the lead reports how much of the face stays hittable, and it's tightened only if that turns out to be almost none.
    - **Sprint-jumps (our pick, 2026-12-15, from the lead's question 55):** a jump or fall that starts from a sprint keeps the run pose in the gun others see until landing and about 0.2 s after (so every machine agrees, since the landing move carries no sprint; our pick, from the lead's question 64), unless the player fires or aims, so the gun doesn't swing up to aim mid-air and drop back on landing. Firing or aiming mid-jump raises it as usual.
    - **Reloads and draws (our pick, 2026-12-15, from the lead's question 78):** the server plays reload and draw animations on every player's body too, so arms and heads are hit where everyone sees them mid-reload (server and players agree within about 2 cm on a real server). What you see is what you hit.
    - **Server cost (our pick, 2026-12-15, from the lead's question 79):** the gun others see costs the server about 27 µs a player on a real test server (about 2 ms a frame for 100 armed players, measured in the editor). Fine for now; the lead measures the packaged server at its next server build and reports if it's much higher.
    - **Prone:** the chest and legs stay on the ground. Only the head, arms, and gun tilt, as far as looks right, and the hit zones follow them. No new limit on how far you can look up or down for now; we found no published PUBG number.
    - **Free look:** the body follows the gun's direction, not the view.
- **Free look and shooting (our pick, 2026-12-02; we found no source for PUBG's rule):** holding Alt turns only your view. The gun, the body, and the aim stay where they were, and a shot goes where the gun points, not where you look. The crosshair hides while you look around. Aiming down sights ends free look and brings the view back to the gun; the view also comes back when you let go of Alt. The server uses the direction of the gun and ignores the free look angle.
    - **In the sky (our pick, 2026-12-10, from the lead's question):** free look works while skydiving and on the parachute, like PUBG, where holding Alt in freefall lets you look around for vehicles and other jumpers without changing your heading ([TechRadar, 2018](https://www.techradar.com/how-to/playerunknown-battlegrounds-tips-and-tricks), "Keep control during freefall"). There's no gun to shoot then, so it only turns the view.
- **Your own vest (lead, 2026-12-01):** your worn vest, rig and pouches aren't drawn in first person, because looking down they cover the hip gun at any useful size. Other players see them as usual. The owner judges it in the next playtest.
- **The gun's own view:** the gun draws with its own field of view and scale, so it never pokes through walls and stays the same size whatever the slider says (our pick). That's Unreal's First Person Rendering, already set up from the template ([Animation](../planning/art-and-sound.md#animation)).

### At the hip

- **Low and right:** the gun sits in the lower right of the screen, angled in toward the center, with the stock at the shoulder.
- **Lower and further off screen than now (owner, 2026-11-24; the placement is our pick):** at the default field of view of 90, the top of the gun sits about a quarter of the screen's height below the crosshair, the stock and the right hand mostly off the bottom right edge, and the muzzle ends about a sixth of the screen's width right of the center. Match it by eye to the PUBG screenshots in `Art/Reference/FirstPerson/` with `GunView`.
- **Hands:** the right hand on the grip, and the left hand under the handguard from below.
- **The hold the owner is aiming for (owner, 2026-12-15):** "See how the guns are held? That's kinda what I'm aiming for but low on the screen like PUBG," showing store shots of a rifle and a carbine held in first person. Our reading, to check with him: both forearms show, coming up from the bottom of the screen; the left hand reaches well forward and wraps around the side of the handguard, thumb over the top, instead of cupping it from below; the right hand has a full grip; and the gun is angled in enough that a little of its top and left side show. The placement stays PUBG's: low, with the clear center above. The shots came from a no-AI store listing, so they aren't saved anywhere or shown to the AI team; these words are the reference.
- **Clear center:** the top of the gun stays below the crosshair, so the middle of the screen is open.
- **Hip fire** goes toward the crosshair, with the category's hip spread ([Handling](handling.md#first-pass)).

### Aiming down sights

- **Centered:** the gun comes up and the sight lines up with the exact center of the screen, so you aim where the crosshair was.
- **Speed:** each category's ADS time ([Handling](handling.md#first-pass)).
- **Zoom:** iron sights and 1x sights zoom in a little (our pick; how much is TBD, matched by eye to the PUBG reference below). Scopes zoom to their power ([Attachments](attachments.md)).
- **Iron sight size (owner's references, 2026-11-23):** the owner sent three screenshots for the lead. They're described here and not kept:
    - **PUBG, the M416 at 100 m zeroing:** the rear sight sits low and fairly small, across about the middle third of the screen's width and mostly below the center. The front post's tip is exactly at the center, and most of the screen around the sight stays clear.
    - **A recent Call of Duty:** the rear ring is big and close, about 40% of the screen's width, with the front post inside it.
    - **Call of Duty: Modern Warfare 2 (2009):** in between, with a compact rear sight and the front sight's round hood at the center.
- **The target (owner OK'd, 2026-11-24):** PUBG's look, the first one: a small, low sight with the front post at the center and a clear view around it, at the default field of view of 90. The Call of Duty shots show how big is too big.

### Arms and sleeves

- **Your outfit shows:** the arms wear the jacket or shirt sleeves and gloves from your wardrobe slots, and show bare arms in your skin tone when those are off ([Wardrobe](skins.md#wardrobe), [Your character](skins.md#your-character)).

### The character for now

1. **Now:** the template's mannequin, already in the project.
2. **Next:** the full low-poly male and female test bodies, one standard face each, made in Blender on Unreal's mannequin skeleton so every animation works on them. The first-person arms come from these bodies (owner, 2026-11-22) ([Your character](skins.md#your-character)).
3. **Final:** characters closer to PUBG's ([Art style](../planning/art-and-sound.md#art-style-low-poly-for-testing)).

Both bodies share one skeleton, one hitbox, and the same first-person arm setup, so every gun and animation works on either (our pick).

## Knockdowns & revives

1. At zero health you're knocked down. You can crawl, but you leave a blood trail. You crawl at 0.8 m/s, two thirds of a prone crawl (owner, 2026-11-24). PUBG publishes no number for it; [its wiki](https://pubg.wiki.gg/wiki/DBNO) only notes that a 2022 update made it 10% faster.
2. A teammate can pick you up while you're knocked. This is slow without an adrenaline syringe.
3. If you bleed out, you can still be revived with a defib, or slowly with CPR.

**Kill credit (planner's picks, 2026-11-22; owner OK'd, 2026-11-24):**

- **The knocker gets the kill** when a knocked player bleeds out, finishes themselves, or is finished by their own squadmate.
- **A player brought back is a live player again:** killing them a second time counts as a new kill for whoever does it.
- **A knocker who leaves the match** still gets the kill in the match results.

**Bodies hold the loot:** a dead player's body stays where it fell and holds everything they carried. While a squadmate could still revive them, it stays a body: anyone can loot it straight from the body, and a looted body can still be revived, with whatever is left on it (owner, 2026-11-22). Once nobody can revive them anymore, or they go to the [comeback duel](#comeback-fight), the body stays where it fell for 30 more seconds (owner, 2026-11-24), then turns into a loot crate with whatever is left on it. It does the same if the player leaves the match. A solo player's body does this too, since nobody can revive them. During those 30 seconds anyone can loot it straight from the body, the same as a revivable one (owner, 2026-11-24).

- **Crates stay all match (owner, 2026-11-24):** emptied ones too, shown open and empty, so they still mark where a fight happened. On the range, a crate clears after 2 minutes.
- **A living player who quits** for good drops everything as a crate where they stood. A dropped connection is different: the character stays where it is for 2 minutes so the player can come back, and it can be shot meanwhile; after that, it's a crate (owner, 2026-11-24).
    - **The 2 minutes count from when the server notices the drop (our pick, 2026-11-24),** not from the last packet, so the player really gets 2 minutes to come back whatever the engine's own timeout is.
    - **Coming back after the character died (our pick, 2026-11-24):** the player is out, the same as any dead player: the death screen, then spectating as under [Death cam and replays](#death-cam-and-replays) (squadmates first, then enemies once the squad is out), or the menu if they choose.
    - **A returning player keeps their kills and damage (our pick, 2026-11-24)** in the match results, whether or not their character survived the hold.
    - **Track damage now (owner, 2026-11-24):** the match server counts each player's damage dealt, kills, knocks, and place from now on, so the results screen and the end-of-match report to the backend have it when they're built. It's cheap to count and hard to add later.
        - **Places go by who went out first (our pick, 2026-11-25):** a squad's place is set when its last player is out for good (dead, or bled out with nobody left to revive). Squads that go out in the same server frame, say the last two to one red zone strike, share the better place. If they were the last squads, they share first place, and it counts as a win for both: both squads get the win, the end screen, and win stats (owner, 2026-11-25, [round 10](../planning/picks-archive.md#round-10-2026-11-25)).
        - **A match with only one team gives no place and no win (the lead's call while coding, 2026-11-25):** with nobody to beat, nothing is ranked, so solo tests and empty servers don't add wins to anyone's stats.
        - **Damage to a knocked enemy counts (our pick, 2026-11-25)** toward damage dealt, as the match server does now. Finishing a knocked player is part of the fight. The lead says PUBG counts it too; we couldn't find a source that says so either way.
    - **A squad player whose held character went down for good but can still be revived (our pick, 2026-11-24):** the body stays a body, not a crate, the same as any squadmate's. A returning player waits on it like any dead squad player: the death screen, then spectating their squad, and back in the body if a squadmate revives them. It turns into a crate only once nobody can revive them.
    - **A held body revived after its 2 minutes ran out (our pick, 2026-11-24)** gets a fresh 2 minutes from the revive, since a player brought back is a live player again. If they still aren't back by then, it's a crate.
    - **Quitting and losing the connection get different menu lines (our pick, 2026-11-24):** a player who quits on purpose sees "You left the match"; one who was lost sees "Connection lost", with the option to rejoin while the hold lasts.
        - **After the hold runs out (our pick, 2026-11-24):** "Connection lost (too late to rejoin)", with no Rejoin button.
        - **A dead player who leaves (our pick, 2026-11-24)** from the death screen or spectating isn't quitting, so they don't see "You left the match": the menu shows their result instead (place and kills), like PUBG's results screen before the lobby.
    - **Leaving from the Esc menu (our pick, 2026-11-24):** the Esc menu has a "Leave match" button, like PUBG's exit to lobby. A living player gets a confirm first ("Leave the match? You can't come back."), and leaving counts as quitting: everything drops as a crate where they stood. A dead or spectating player leaves without a confirm.
    - **Coming back after a crash (our pick, 2026-11-24):** logging in again while held in a match takes over the old session instead of being refused as already online, and sends the player straight back to that match server. Once the hold is over, a login goes to the menu as usual.
- **A body shows what it still holds (owner, 2026-11-24):** its vest, helmet, backpack, and guns stay visible until someone takes them, and each disappears as it's taken. The body keeps showing the rest until the body itself goes (owner: "Yes until the body disappears").
- **Swapping from a body or crate (owner, 2026-11-24):** taking a vest, helmet, or backpack from a body or crate puts your old one into that body or crate, so the loot stays in one place. Swapping from the ground drops your old one on the ground, as on [Carry weight](armor.md#carry-weight).
- **Looting a squadmate's body (owner, 2026-11-24):** tap F opens its loot, and hold F revives them (with your defib if you carry one, CPR if not). A knocked squadmate is still alive, so F on them only picks them up; they can't be looted.

**Self-revive kits** let you get up on your own, like PUBG's. They spawn more often in solos and less often in duos, trios, and quads.

**No knockdown shields.**

**Adrenaline** items are rare and have two uses: PUBG's full boost ([Healing](healing.md#boost-bar)) and a quick teammate pickup. They replace the infinite-stamina idea, since original PUBG had no stamina. You don't need one in your hands to use it.

## Comeback fight

Warzone-style 1v1 duels (owner, 2026-11-22):

- **The duel:** when you're out, you go to the comeback arena and fight another player 1v1. The winner redeploys into the match by helicopter, like PUBG's on Taego (owner, 2026-11-25), jumping out over the safe area with a parachute (owner OK'd, 2026-11-25; [Aircraft](match-flow.md#aircraft)).
- **One redeploy:** each player gets one comeback per match. Winning, redeploying, and dying again ends your match, unless you've made another comeback at a [workbench](crafting.md#what-a-workbench-makes) with scrap.
- **Only early:** the arena is open for the first couple of circles (first pass: until phase 2 ends). When it closes, anyone still waiting or fighting there redeploys for free.
- **Loadouts (owner, 2026-11-22):** both players get the same random gun from the match's pool, and the winner keeps it when they redeploy.
- **The arena** is hidden underground, so it never gets in the way of the match (owner). It has several small layouts, and each duel rolls one (owner, 2026-11-22).
- **Timer:** after 60 seconds a capture point opens, and whoever takes it wins (owner), like the flag in Warzone's Gulag.
- **Your body when you go:** going to the duel leaves your body for 30 seconds, then turns it into a loot crate, as on [Bodies hold the loot](#knockdowns-revives). If you win, you redeploy with only the duel's gun and what the arena gives you.

**Breakout (rare event):** in duos, trios, and quads only, a rare event brings every eliminated player back into the match at once, like Warzone's Jailbreak.

## Vehicles and water

Lots of vehicles of our own, picked for what each map needs. Ziplines are part of the map too. Trains could run on maps with rail, and a gondola could carry players up a mountain on a future map.

The lineup (owner, 2026-11-22): each PUBG vehicle gets a stand-in based on a similar real vehicle, with an Eastern Bloc look to fit the first map. Names are Russian nature and animal words, the way Soviet cars had names like Volga and Niva ([Game names](../planning/game-names.md#vehicles)). Seats and top speeds start at PUBG's, where known.

| Ours | Based on | Replaces (PUBG) | Seats | Top speed (PUBG) |
| --- | --- | --- | --- | --- |
| **Vesna 12** | Lada 2101-style sedan | Dacia 1300 | 4 | 139 km/h |
| **Barsuk 4** | UAZ-469-style jeep, open or closed top | UAZ | 5 | 105 km/h open, 115 km/h closed |
| **Barsuk 4 Winter** | The same jeep on snow tires | Zima | — | — |
| **Peschanka** | Dune buggy | Buggy | 2 | 100 km/h |
| **Strizh 350** | Jawa 350-style road motorcycle | Motorcycle | 2 | 152 km/h |
| **Sever S-650** | Ural-style sidecar motorcycle | Motorcycle with sidecar | 3 | 130 km/h |
| **Tushkan** | Enduro dirt bike | Dirt Bike | — | — |
| **Pchelka** | Vyatka-style scooter | Scooter | 2 | — |
| **Kuznechik** | Three-wheeled cargo scooter | Tukshai | 3 | — |
| **Yastreb 24** | The Volga sedan with the KGB's V8 | Mirado | 4 | 152 km/h |
| **Burlak** | Small pickup | Pickup and Rony (merged) | 4 | 110 km/h |
| **Karavai** | UAZ-452 "loaf" van | Van | 6 | 110 km/h |
| **Molniya GT** | Sports coupe | Coupe RB | — | — |
| **Zayats** | Zaporozhets-style small car | Pony Coupe | — | — |
| **Bobr** | Small cab-over truck | Porter | — | — |
| **Lis** | Niva-style small 4x4 | Blanc | — | — |
| **Gus** | Soviet minibus | Pico Bus | — | — |
| **Kaban** | Four-wheeler | Quad | — | — |
| **Purga** | Soviet snowmobile | Snowmobile | 2 | — |
| **Ezh** | Amphibious scout car, called in with a flare gun ([Care packages](match-flow.md#care-packages)) | BRDM-2 | — | — |
| **Baklan** | Motorboat | Boat (PG-117) | 5 | 90 km/h |
| **Tyulen** | Jet ski | Aquarail | 2 | 90 km/h |
| **Veter** | Propeller airboat | Airboat | — | — |
| **Zhuravl** | Two-seat motor glider | Motor Glider | 2 | — |
| Patrol car | A Vesna 12 in police colors | Pillar Security Car | 4 | — |
| Kvass truck | A Soviet street kvass barrel truck | Food Truck | — | — |
| Mountain bike | Bicycle | Mountain Bike | 1 | — |
| Inflatable boat | Rubber boat | Inflatable Boat | — | — |
| **Pakhar** (new) | Belarus-style farm tractor | — | — | — |
| **Mamont** (new) | Ural-style 6x6 army truck: slow but tough | — | — | — |

Dashes are numbers the sources checked don't give. Each map gets the vehicles that fit it (owner, 2026-11-22): boats on the coast, cars in towns, police vehicles near the police station, and so on. Snow vehicles fit snow maps. On Teplov, the Zhuravl motor gliders spawn at Object 7's airfield, by its glider hangars and on the apron (our pick, 2026-11-23; [Our own spots](maps.md#our-own-spots)).


- **Fuel and tires:** like PUBG, vehicles run out of fuel and need refilling, and their tires can be shot out.
- **Rain (owner, 2026-11-24):** vehicles grip less and take longer to stop on wet ground, during rain and for 2 minutes after ([Weather](match-flow.md#weather)).
- **Swimming:** players can swim and dive underwater to break line of sight, like PUBG.

## Melee

- **Key:** tap X for a quick melee attack. Hold X to stow your guns and pull out your melee weapon, which lets you run faster.
- **Stowed means melee (owner, 2026-11-25):** "i want the melee weapon to be pubgs version of stowed weapons, basically if i hold x you bring out your melee if you have it, if you have no melee its your fists". Melee takes the place of PUBG's stowed weapons (PUBG's X puts your guns away and leaves you unarmed). Here, putting your guns away always puts your melee weapon in your hands, or your fists if you have no melee weapon, such as after throwing yours. There's no separate empty-handed state. A slot key (1 to 5) draws a gun again, and holding X with melee already out inspects it.
- **Quick hit timing (owner OK'd, 2026-11-24):** the hit lands 0.3 s after the tap, faster than pulling the melee weapon out (0.5 s), then the gun comes back with its own ready time. A gun with a bayonet stabs at once, without putting the gun away.
- **Fists' speed:** running with your fists out is the same 6.3 m/s as any melee out, PUBG's unarmed speed.
- **How melee is held (owner, 2026-11-24):** ready to use, raised in front of you with the watch showing, like you're about to swing. The one exception is free look (Alt), when the hands stay where they were while you look around. Inspect animations can wait.
- **Fists (owner, 2026-11-23):** a melee pick like all the others, with the same numbers. They're for players who just want to punch and show off their gloves and watch: the inspect holds up both hands to show the gloves from your wardrobe and the wrist watch ([Wrist watch](match-flow.md#wrist-watch)). With no melee weapon in hand, such as after throwing yours, you fight with your fists the same way.
- **Your own melee:** every player brings their own melee weapon into every match, so landings start as knife fights, not fist fights. Players pick it like an outfit and unlock new ones through seasons, challenges, and mastery ([Skins and mastery](skins.md#melee-weapons)), so they can be katana people, scythe people, or knife people. Melee is rarely used in PUBG; owning one gives players something of their own.
- **All the same in a fight:** every owned melee weapon has the same damage, reach, swing speed, and run speed. They differ only in look, sound, and animations, including the inspect, so owning one never gives an edge. First pass (our pick, from PUBG's machete, sickle, and crowbar):

    | | Number | Basis |
    | --- | --- | --- |
    | Damage to the chest and stomach | 60 | PUBG's machete, sickle, and crowbar (its pan does 80) |
    | Head | 90 (×1.5) | Our pick: two head hits, never one, so no lucky one-shots ([Hit zones](ttk.md#hit-zones)) |
    | Neck | 63 (0.7 × the head) | Our hit zone rule |
    | Arms and legs | 36 (×0.6) | Our pick |
    | Armor | Cuts melee like bullets: 60 becomes 42, 36, or 27 through tier 1, 2, or 3 vests | PUBG: vests cut melee the same as bullets |
    | Hits to kill to the body | 2 with no vest, 3 through tier 1 or 2, 4 through tier 3 | Same as PUBG's machete |
    | Time between swings | 0.8 s, shared by swings and quick hits | Our pick |
    | Reach | 1.5 m | Our pick |
    | Ready time | 0.5 s | PUBG's melee ready delay |
    | Run speed with it out | 6.3 m/s | PUBG's unarmed and melee speed ([Handling](handling.md)) |

- **No melee spam (owner, 2026-11-24, from playtest round 8):** the 0.8 s between swings is checked on the server and counted from the start of the last swing, so clicking faster does nothing. Swings and quick hits (tap X) share the one timer, so mixing them can't beat it. Holding or spamming the button queues at most one more swing. Each hit takes 0.3 s to land after the swing starts, so the fastest kill on a player with no vest is two hits 0.8 s apart. Being hit doesn't stagger or slow you, like PUBG; the damage flash shows the hit.
    - **A swing already started still lands (our pick, 2026-11-24):** if you swing and then die or get knocked in the 0.3 s before the hit, the hit still lands, the same as a bullet already in the air. Two players knifing each other at once can both count. A swing can't start once you're down.
    - **Putting it away calls the swing off (our pick, 2026-11-25, the lead's question):** putting melee away or drawing a gun in the 0.3 s before the hit cancels that hit, as the build does now. Being knocked or killed isn't your choice, so that swing still lands; a swap is, so it's a feint, not a free hit. The 0.8 s timer still counts from the swing's start, so feinting can't speed up the next swing.
    - **Holding the button keeps swinging (our pick, 2026-11-24):** holding left mouse with melee out swings every 0.8 s until you let go, the same rate as the fastest clicking, so neither beats the other. Clicking still queues at most one more swing.
    - **A swing hits everything in its path (owner, 2026-12-17):** "melee should hit anything in its swing". Our reading: the hit follows the swing's arc instead of one line at the crosshair, and everyone it passes through within reach is hit, once each per swing. Walls still stop it. The width of the arc is TBD, to tune in play.
- **One swing time for every melee (our pick, OK'd by the owner on the round 12 picks page, 2026-11-25):** the owner said "the swing needs to work fo all meles so the time might be a little longer". Not timed yet (lead, 2026-12-02): whether 0.8 s suits the scythe hasn't been tested, so 0.8 s stays until it is. Every melee keeps the same swing time, since they're all the same in a fight. Time the slowest two-handed swing that still looks right (the scythe) and set the shared time between swings to fit it, up to 1.0 s (from 0.8 s); the hit lands partway through it, at the same share of the swing. The quick hit's 0.3 s (owner OK'd) stays.
- **One- or two-handed (our pick, OK'd by the owner on the round 12 picks page, 2026-11-25):** the look only, with the same numbers. Two-handed: scythe (owner), pitchfork, axe, katana, baseball bat, shovel, entrenching tool, pickaxe, war hammer, bo staff, cricket bat, hockey stick, golf club, broom, guitar. Everything else is one-handed, with the left fist low on the left.
    - **Two-handed grips (our pick, 2026-12-01, the lead's question):** each two-handed look takes one of three holds, read by the game's melee generator. Every two-handed look above is in exactly one row.

        | Grip | Hands | Looks |
        | --- | --- | --- |
        | Bat | Both hands together near the end of the handle, right hand above the left | Axe, katana, baseball bat, entrenching tool, pickaxe, war hammer, cricket bat, golf club, guitar |
        | Pole | One hand at the end, the other partway down the shaft | Scythe, pitchfork, shovel, hockey stick, broom |
        | Staff | Hands at about the thirds, palms facing | Bo staff |

- **Melee in the slot list (owner, 2026-11-24):** the melee weapon shows on the HUD and in the inventory right under the pistol (slot 3), with no number of its own, since it has its own key. The HUD's list runs from 5 at the top down to 1, so there it sits between 3 and 2 (our pick: the owner said "under pistol", so it stays next to the pistol on both).
- **Inspects:** every melee weapon gets its own inspect animation, and you can inspect while running with it out (hold X; no separate inspect key, our pick 2026-11-23), like flipping a butterfly knife open, spinning a karambit, or resting a scythe on your shoulder.
- **The roster:** all sorts, with plain names and no brands. The owner's picks are scythes, knives of different kinds, machetes, and brass knuckles. A starting list:

    | Kind | Weapons |
    | --- | --- |
    | Unarmed | Fists, taped fists |
    | Knives | Combat knife, hunting knife, folding knife, butterfly knife, karambit, kukri, tanto, bayonet |
    | Big blades | Machete, cleaver, hatchet, axe, cavalry sabre, katana |
    | Farm tools | Scythe, sickle, pitchfork |
    | Tools | Crowbar, shovel, entrenching tool, pickaxe, wrench, tire iron |
    | Blunt | Brass knuckles, baseball bat, police baton, lead pipe, rolling pin, trench club |
    | Hammers | Claw hammer, ball-peen hammer, mallet, war hammer |
    | Military | Trench knife, bowie knife, tomahawk |
    | Martial arts | Nunchaku, tonfa, kama, bo staff |
    | Historic | Gladius, cutlass, rapier, mace |
    | Sports | Cricket bat, hockey stick, golf club |
    | Everyday | Umbrella, broom, chair leg, guitar, skateboard |
    | Joke and event rewards | A fish, a rubber chicken, a giant spoon |

- **Pans and breaching tools** are class items, not melee: pans block bullets, and breaching tools (the sledgehammer, bigger hammers, an entry bar, and a door ram) break in. Both hit harder than melee ([Pans](class-items.md#pans), [Breaching tools](class-items.md#breaching-tools)). Owned hammers are the hand-sized ones; the big ones are breaching tools.
- **Bayonets:** a version that really had a bayonet lug has a chance to spawn with a bayonet fitted, for a quicker melee: a stab with the gun still up, instead of switching to your melee. Same damage as any melee hit. First pass (our pick): a 1 in 4 chance, rolled when the gun spawns. The gun pages will need to mark which versions had a lug.
- **Throwing knives** are a throwable you pick back up ([Throwables](weapon-pool.md#throwing-knives)).
- **Throwing your melee (owner, 2026-11-23):** every melee weapon can be thrown for the same damage, like PUBG's thrown melee. It lands where it hits, and you go pick it back up; until then you fight with your fists. Fists can't be thrown (our pick).
    - **How to throw (our pick, 2026-11-23):** with the melee weapon out, hold right mouse to aim, which shows an arc like a grenade's, and press left mouse to throw. This is PUBG's way ([ComicBook.com](https://comicbook.com/gaming/news/pubg-throw-items-weapons)).
    - **The throw arc (owner, 2026-11-24):** while you aim a throw (right mouse with a melee weapon or a throwable out), a thin dotted white line shows the path the throw will take, from your hand to where it lands, and a small flat ring marks the landing spot on whatever it hits first. The line stops there, so a wall or a ceiling in the way is plain to see. It updates as you look around, fades out toward the far end, and only you see it. Grenades use the same arc; their bounces aren't shown. As far as we found, PUBG on PC didn't draw an arc in 2017–2018 (throws were learned by feel); PUBG Mobile and later shooters do. It's on by default, with a switch in Settings > Gameplay for players who want it off.
    - **Flight (owner OK'd, 2026-11-24):** thrown at 20 m/s with normal gravity, which carries about 40 m at most, PUBG's longest melee throw ([ComicBook.com](https://comicbook.com/gaming/news/pubg-throw-items-weapons)). PUBG cuts thrown damage past 15 m; ours keeps the same damage at any range, as the owner set.
    - **Who picks it up (owner, 2026-11-24):** anyone, like PUBG. Once it lands, any player can pick it up and use it for the rest of the match, and only that match: next match everyone has their own pick again, and nobody gains or loses an unlock (owner, 2026-11-25, [round 10](../planning/picks-archive.md#round-10-2026-11-25)). Picking one up while you already carry a melee weapon swaps them: yours drops where you stand, like PUBG (our pick, 2026-11-25, the lead's question).

## Built-in tools

Every player carries a few small tools for in-game actions. They aren't items or melee weapons, take no slot, and are used with the interact key.

- **Wire cutters:** cut a gap in a wire fence quietly, in about 3 seconds (our pick). Driving through a fence is fast but loud. They also cut a [cash balloon](match-flow.md#mini-heists)'s line, which takes about 10 seconds (owner, 2026-11-25).
- **Small hammer:** nails doors shut, so anyone coming in has to shoot or breach their way through, or use a window ([Nailing doors shut](#nailing-doors-shut)). It can't break doors or walls; that takes a [breaching tool](class-items.md#breaching-tools).
- **Small crowbar (idea):** pries open wooden boxes. Where wooden boxes show up is left for later (owner, 2026-11-22). It's not the crowbar melee look or the entry bar breaching tool, and it can't open doors.
- **Screwdriver (owner, 2026-11-22):** switches a building's lights off at its fuse box at night ([Time of day](match-flow.md#time-of-day-and-weather)), unscrews vent covers for a quiet way in, and picks small locks, like a [briefcase](loot.md#briefcases)'s.
- **Utility knife (owner OK'd, 2026-11-25):** cuts a painting out of its frame in about 5 s ([Paintings](match-flow.md#paintings)). It's not a melee weapon.
- **More tools** can come later.

### Nailing doors shut

The hammer drives nails through the door into its frame, so there's nothing to carry (owner, 2026-11-22). First pass (our pick, timing the owner's):

- **Wood doors only:** metal doors can't be nailed, and a door that's been destroyed can't be nailed shut.
- **Nailing:** about 4 seconds per door, from either side. The hammering is loud, so players nearby hear it.
- **Getting through from outside:** break the door. Shooting it is easy with any gun: a wood door breaks after about 120 damage of gunfire, about 3 rifle shots, 4 pistol shots, or one close buckshot blast. A [breaching tool](class-items.md#breaching-tools) or explosives also work. A broken door is gone for the match.
- **From inside:** pull the nails with the hammer's claw in about 3 seconds, quietly, and the door works again.
- **Windows stay open:** windows can't be nailed, so there's always a way in.

## Dog tags

Every player wears dog tags that can't be taken off.

- **Collecting:** when you kill someone, you or a teammate can pick up their tags from the body.
- **Confirmed kills:** collected tags give bonus XP and go into your personal collection of players you've confirmed killed. A teammate collecting them still counts as confirmed for you.

## Tracks and animals

- **Footprints** show in snow, mud, and similar ground, and **tire tracks** show where vehicles went.
- **Birds give you away (owner, 2026-11-22):** birds in trees and on buildings fly off when players get close, like Hunt: Showdown's crows, so a flock taking off tells others someone's there. Birds are the only animals for now: no farm dogs or livestock, since the owner isn't sure other animals belong.
- **Noise makers:** the birds, [robot guards](match-flow.md#robot-guards-idea), and other things that react to players are player locators more than threats, like Hunt's crows, barking dogs, and spooked horses.

## Buildings & materials

Buildings are semi-destructible, kept simple: doors, windows, and specific walls can break. Materials matter too.

Wire fences (owner, 2026-11-22): drive straight through them like PUBG, fast but loud, or cut a quiet gap with the wire cutters every player carries ([Built-in tools](#built-in-tools)).

- Wood can be shot through.
- Thin metal can be shot through by some weapons.

## Match setup

- **Parties (owner, 2026-11-24):** you build your squad in the menu before you press Play, the way PUBG's lobby does ([PUBG support](https://support.pubg.com/hc/en-us/articles/115004169853-How-do-I-play-in-Duo-or-Squad-modes)).
    - **Inviting:** a plus button next to your squad in the menu opens your friends list (who's online first) and a search by player name. Invites show as a pop-up with Accept and Decline, and run out after 60 seconds.
    - **In the menu:** everyone in your party stands beside you in the middle of the menu, with their name, their squad color, and a Ready tick. The one who made the party leads it (a crown by their name); they pick the mode, region, and fill, and only they can press Play.
    - **Queuing together:** Play works once everyone has ticked Ready. The matchmaker puts the whole party in one squad. If the party is smaller than the mode, Fill adds strangers to make it up, and No fill plays short. A party bigger than the mode can't press Play for it.
    - **In the match:** the party is one squad, in the pre-match lobby too, with its colors and numbers on the map.
    - **After a match:** everyone goes back to the menu still in the party. Anyone can leave; the leader can remove someone, and if the leader leaves, the next to join leads.
    - **For the backend:** parties live in the backend (create, invite, accept, leave, remove, hand over the lead, ready), and the matchmaker takes a party as one ticket. A match server gets each squad's members at join. Until then, the `Squad` test command stands in.
- **Modes:** official matchmaking is solos, duos, trios, and quads. Custom game lobbies can have bigger squads, and so can special game modes that need them (owner, 2026-11-22). [Casual mode](#casual-mode) puts you or your squad against a lobby of bots, with third person allowed (owner, 2026-11-25).
- **Normal and ranked (owner, 2026-11-25):** "there will be a normal mode and a ranked mode for that, normal mode is just random people no SBMM, then ranked is SBMM."
    - **Normal:** random players, with no skill-based matchmaking. Bots backfill any empty slots, just to fill the match (owner, 2026-11-25).
    - <a id="ranked"></a>**Ranked:** a separate playlist with skill-based matchmaking (SBMM), where ranked progress is earned. No bots: only real players, so searches may take longer (owner, 2026-11-25: "bots back fill on normal just to fill, but on ranked there is no fill but potentially longer search times, tho we may make a cutoff for filling games so that it can start and play").
    - **Ranked cutoff (owner, 2026-11-25):** a ranked search that can't fill starts anyway after a wait, with no bots, and the longer the wait, the fewer players it needs (owner: "we should have tiers like if 20 people are waiting for 10 minutes, 60 for 5 etc etc"). The owner's tiers are at least 64 players after 3 minutes, 60 after 5, and 20 after 10; our pick fills the gap with 40 after 7.

        | Waiting | Starts with at least |
        | --- | --- |
        | 3 minutes | 64 players (owner) |
        | 5 minutes | 60 players (owner) |
        | 7 minutes | 40 players (our pick) |
        | 10 minutes | 20 players (owner) |
- **Custom matches and fun modes:** private custom matches for friends, streamers, and tournaments, plus rotating fun modes. Later, a full custom rules set ([Custom games and mods](#custom-games-and-mods-later)).
- **Practice lobby:** a private lobby where a player can try every gun, version, and vehicle.
- **Victory line:** the game gets its own line for a win, like PUBG's "Winner winner chicken dinner." Ours is "The island is yours" (owner, 2026-11-22). The line is rolled from a few, with different lines for solo and squads (owner). First lines (our pick): solo gets "The island is yours" or "Last one standing", and squads "The island is yours" or "Last squad standing".
- **Player count:** set by each map's size; 100 on the first map ([Maps](maps.md)).
- **Zone:** works like PUBG's, with damage that grows the deeper outside you are, so zone camping doesn't pay ([Match flow](match-flow.md#the-zone)).
- **Red zones:** PUBG's red zone in several forms (bombardment, smoke, gas, and more to come), each announced by an air raid siren ([Match flow](match-flow.md#red-zones)).
- **Plane and parachutes:** a random plane path and PUBG-style parachutes ([Match flow](match-flow.md#the-plane)).
- **Crates:** arrive by air drop at random ([Match flow](match-flow.md#care-packages)).
- **Vaults:** locked vaults opened with rare keys, like Apex's ([Match flow](match-flow.md#vaults-and-keys)).
- **Time and weather:** time passes during a match, from day into night or night into morning, and weather can change ([Match flow](match-flow.md#time-of-day-and-weather)).
- **Wrist watch:** always on the left wrist, showing the in-game time ([Match flow](match-flow.md#wrist-watch)).
- **Hot loot zones:** yes.

## Custom games and mods (later)

- **Custom rules:** a full rules set for custom games, so hosts can change things like the gun pool, loot amounts, zone speed and damage, team size, respawns, and which items spawn.
- **Map editor:** an add-on map editor, so players can build their own maps.
- **Workshop:** players share maps and other content through a workshop, like Steam Workshop.
- **Legal side:** player-made content needs its own terms, covering who owns it and what's allowed, before it's opened up ([Legal review](../planning/legal-review.md#the-list)).

## Sound

Sound is a major focus.

- **Real sound travel:** sound moves at its real speed, about 343 m/s, so a shot 300 m away is heard almost a second after it's fired.
- **Bullet crack:** bullets still faster than sound crack as they fly past you. The crack lands before the bang, so the gap between them hints at how far away the shooter is. Subsonic rounds, like .45 ACP and the [VSS](../weapons/battle-rifles/vss.md)'s 9×39mm, don't crack.

- **Proximity chat:** nearby players, enemies included, can hear each other talk, like PUBG.
- **No suppression effect (owner, 2026-11-22):** near misses only make noise, like PUBG's, with no blur or shake.

How gun sounds are layered and sourced is on [Gun art and sound](../planning/art-and-sound.md#sound). Every sound the game needs, and how far each carries, is on the [Sound list](../planning/sound-list.md) (owner asked, 2026-11-24).

## Death cam and replays

- **Death cam:** after you die, see the moment from the shooter's view, like PUBG's.
- **Spectating squadmates:** once you're out, watch your squadmates who are still alive, switching between them.
- **Spectating enemies:** once your whole squad is out, watch other players still in the match, starting with whoever finished your squad, until the match ends.
- **Replays:** matches can be watched back afterward. Death cams, spectating, and replays help players learn and help spot cheaters.
- **Spectating delay (our pick):** what you see runs a few seconds behind, so a squad that's out can't call out live positions to anyone.

## Bots

The owner's picks (2026-11-22). First pass for how they play (our pick):

- **Where:** bots fill the lobby and any empty slots in a match, so games feel full ([Pre-match lobby](match-flow.md#pre-match-lobby)). Normal matches only: ranked never has bots (owner, 2026-11-25; [Normal and ranked](#ranked)). In [casual mode](#casual-mode), every slot but your squad's is a bot.
- **Not marked:** like PUBG, nothing shows that a player is a bot.
- **Skill:** three levels, easy, normal, and hard, set per match. The level sets how fast they react, how far away they notice players, and how well they aim and control recoil.
- **How they play (our pick):** they jump from the plane like players, loot the buildings near where they land, move in with the zone, heal when hurt, and fight players they see or hear.

### Bots for the first milestone

The first milestone is a solo match against bots, start to end (owner, 2026-12-17: "the first main milestone is now a solo match against bots, start to end, so I can see how it feels"). This is what bots need for that match. All of it is our pick (planner, 2026-12-17), and every number is a placeholder to tune once the owner has played against them.

**How PUBG did it.** PUBG added bots to PC in Update 7.2 (May 2020). They could walk, run, crouch, go prone, shoot, do low parkour, swim, parachute and loot; leaning, jumping, ledge grabs and throwables were to come later. They appeared in normal matches only, fewer as a player's skill went up, and were never put on a player's team ([TheSixthAxis: Update 7.2 patch notes](https://www.thesixthaxis.com/2020/05/20/pubg-update-7-2-pc-bots-ranked-patch-notes/)). Players later called them "laser-accurate", and they were toned down in June 2021 ([PC Gamer](https://www.pcgamer.com/pubgs-terrifying-bots-have-been-toned-back-down)). Our take: start with bots that are beatable and readable, not sharp.

**Same rules as players.** A bot is a normal player character driven by an AI controller on the server. It uses the same movement, guns, random recoil, bullet travel and drop, damage, armor, healing, inventory, carry weight and zone damage as a player, through the same server code. Nothing a bot does skips a rule a player has to follow, so the match tests the real game.

**What a bot does, in order.**

1. **Lobby:** spawns on the map like a player, wanders a little, takes no damage.
2. **Plane and jump:** picks a landing spot when the plane takes off (a spread of towns and huts, weighted toward spots near the flight path, so not everyone lands in one place) and jumps when the plane is closest to it, opening the chute at the normal height. A few bots (our pick, 1 in 10) wait until the end of the flight, like real late jumpers.
3. **Looting:** goes through the buildings near where it landed, picks up a gun and ammo for it first, then armor, a helmet, a pack and meds, then moves on. It loots until it has a loadout like a player's for that phase (below), so bots aren't empty and aren't fully kitted in the first minute.
4. **The zone:** heads for the next circle once it's announced, early enough to get in before the edge closes (it plans from its distance and the zone's timer), and moves to cover near the edge when it gets there. Late in the match it stays inside the circle.
5. **Fighting:** fights players and other bots it notices (below). It takes cover when shot, reloads behind cover when it can, and pushes a target it has hurt. It breaks off to run from the zone if the zone is about to catch it.
6. **Healing:** heals behind cover when hurt and not under fire, using the match's meds like a player (bandages under about 75 health, first aid or a med kit when low, boosts before a fight late in the match).
7. **Knocked or dead:** solo bots die like solo players and drop their loot in a body crate. A player's win screen counts bot kills like player kills here (casual mode's quarter-kill rule is for progression later).

**Loot targets by phase (our pick).** Like PUBG, a bot stops looting once it has about what a player usually carries at that point:

| Phase | Bot carries (our pick) |
| --- | --- |
| Landing to phase 1 | One gun with 60 to 90 rounds, tier 1 armor or a helmet if found, a few bandages |
| Phases 2 to 3 | Two guns, tier 1 or 2 vest and helmet, a tier 1 or 2 pack, bandages, a first aid kit, a boost |
| Phase 4 on | Two guns with sights, tier 2 or 3 gear, first aid kits, boosts |

If the buildings near it have run dry, a bot moves on to the next spot rather than staying empty.

**Noticing players.** A bot sees a player in its view cone (our pick, 120 degrees) within its notice range, with a clear line of sight, and hears gunshots and footsteps within their normal ranges ([Sound](#sound), [Footsteps](../planning/sound-list.md)). A player prone in grass or in shadow is noticed later. It turns toward what it heard and searches.

**Skill levels (our pick).** The match's level sets these; normal is the default:

| Setting | Easy | Normal | Hard |
| --- | --- | --- | --- |
| Reaction time before the first shot | 1.0 s | 0.6 s | 0.35 s |
| Notice range in the open | 100 m | 200 m | 300 m |
| Aim error at 50 m (how far off its aim point starts) | 1.5 m | 0.8 m | 0.4 m |
| Aim settling (how fast the error shrinks while it keeps firing) | slow | medium | fast |
| Recoil control (share of the kick it pulls down) | 30% | 60% | 80% |
| Longest range it will fire at | 75 m | 150 m | 250 m |

Aim error grows with range and with the target's speed, and shrinks while the bot keeps tracking, so first shots at a running target mostly miss. Bots fire in bursts at range and full auto up close, and don't take long shots with guns made for close range (the complaint about PUBG's bots).

**Not needed for the first milestone:** squads of bots, bots using throwables, vehicles, vaults and red zones, leaning and vaulting over walls, ladders, melee (fists only if they have no gun), the defib and revives, and different personalities. They come later, in that rough order.

**Size of the match.** A full match is you and 99 bots on the [first map](maps.md). The bot count is a setting, so the lead can start with fewer while it checks the server keeps up, then raise it.

**Tests:** a `Bots <count> [easy|normal|hard]` test command fills the lobby; bot specs check that a bot follows the same refusals a player gets (no firing with no ammo, carry limit, no damage in the lobby).

## Casual mode

Our own casual mode (owner, 2026-11-25): "another thing i want to make note of is our own casual mode which is you or your team vs a lobby of AI, where 3rd person is allowed". A match where you, or your squad, play against a full lobby of [bots](#bots). It's the one mode where third person is allowed.

PUBG's Casual Mode (patch 13.2, 2022) is close: about 10 real players dropped into a match mostly filled with bots, the rest of the match as normal, and up to three casual games a day ([Dot Esports: Casual Mode](https://dotesports.com/pubg/news/what-is-casual-mode-in-pubg)). Ours goes further: only your squad is real.

- **Who's in it (owner):** you or your squad, and bots in every other slot.
- **Third person (owner):** allowed. A key switches between first and third person at any time, like PUBG's third-person modes, and aiming down sights is always first person (owner, 2026-11-25).
- **The match (owner, 2026-11-25):** the normal maps and rules: the zone, loot, heists, care packages, and the rest.
- **Bot skill (owner, 2026-11-25):** you pick easy, normal, or hard before you press Play ([Bots](#bots)).
- **Rewards (owner, 2026-11-25):** "yes but we would allow more or less cash and xp based on the difficulty. and the kills for gun mastery will count as 1/4 so you have to kill 4x the amount of bots to get those sorts of things done. scrap is still normal rate since its only used in game. and yes on the rules and maps are the same, and you can pick what you want. yes a key switch perspectives and aiming down sights is first person"
    - **Cash and XP** scale with the bot skill you pick: more on hard, less on easy. Easy 50%, normal 75%, hard 100% of a normal match, kept for now (owner, 2026-11-25: "we will keep those percentages for now, depends on how cracked the hard bots are"); retune once the hard bots have been played against.
    - **Gun mastery:** a bot kill counts as a quarter of a kill, so mastery and other kill challenges take four times the bots ([Weapon mastery](skins.md#weapon-mastery)).
    - **Scrap** comes at the normal rate, since it's only used in the match.
    - **Quests** scale with the bot skill, like cash (owner, 2026-11-25).
    - **No ranked progress** (owner, 2026-11-25); that's what [ranked](#ranked) is for.
    - **No daily limit (owner, 2026-11-25):** it's for people who just want to play and still progress. The owner: "yes we dont want a daily limit this for the people who just wanna game but still progress, and yeah quests should scale with bots yeah, no ranked progress, there will be a normal mode and a ranked mode for that, normal mode is just random people no SBMM, then ranked is SBMM"
- **On the menu:** a Casual mode next to the others on the Play tab (our pick).

## Training map

A practice map, like PUBG's Training Mode (owner, 2026-11-22). PUBG added it in 2018 on its own 2 × 2 km map for 5 to 20 players, and later added a list of stations you teleport between. The owner's screenshot of the current one is the reference; it's described here and not kept. Write-up for the lead (2026-11-23; owner OK'd, 2026-11-24):

- **Getting in:** a Training button on the menu's Play tab, next to the modes. It puts you straight into a training server, with no queue and no plane. Up to 20 players, solo or with your squad.
- **The map:** its own small island, about 2 × 2 km, in the game's look. Players can't hurt each other outside the arena, there's no zone, and ammo and meds are free from the tables.
- **Getting around:** open the map (M) and pick a station to teleport there, like the current PUBG one. You can also walk or drive between them.
- **Stations:**

    | Station | What's there |
    | --- | --- |
    | Firing range | Open ground with distance boards every 50 m out to 200 m, then targets at 400 m and 800 m and one at 1 km. Standing targets, targets that slide left and right, and a board that shows where each shot hit |
    | Gun tables | Every gun version, attachment, armor piece, med, throwable, and melee weapon, not only the current pool. Ammo for every caliber |
    | Close quarters | An indoor range with pop-up targets, and a town block built from the [building kit](maps.md#towns-and-buildings) |
    | Grenade pit | Throwables, with distance marks and targets in trenches and windows |
    | Driving | A ring road, a race track, an off-road course, stunt ramps, a bridge, a parking lot with every vehicle, and docks with boats and water ramps |
    | Drive-by range | A loop where one player drives and the others shoot at targets from the seats |
    | Jump tower | Parachute practice: a tower and a plane loop over landing circles, to practice landing far and landing fast |
    | Movement course | Vaulting, climbing, windows, fences, and swimming |
    | Aim and hearing drills | Aim drills, and drills for telling where footsteps and gunshots come from |
    | Arena | Fights against a bot that always fights back ([Bots](#bots)), or one on one against another player. You set how many rounds outside the arena; a run against the bot ends if you die |

- **The training panel:** a key (T, our pick) opens a panel to spawn any item or vehicle at your feet, set the time of day and weather, and reset the targets. It's the lead's test bench and sky panel, built for players.
- **Getting melee and other items on the range (our pick, OK'd by the owner on the round 12 picks page, 2026-11-25):** the owner asked for melee pedestals "or one big ingame menu sorted by category". One menu: the training panel's spawn list, sorted by category (guns, attachments, armor and packs, meds, throwables, melee, class items), since there are dozens of melee looks. The existing gun and backpack stands stay.
- **Target dummies wear real gear (our pick, from the lead's question, 2026-12-01):** the range's loadout dummies are player bodies like the revive dummies, not boxy targets, so their gear shows and takes hits exactly as on a player (same hit zones, same armor). Each rolls a helmet, a vest combo, and a backpack with the Medium area's odds on [Loot](loot.md) (a typical mid-match player), so packs show too; the training panel can reroll a dummy or set its gear. Revive dummies wear the same rolled loadout. The readout (damage per hit, time to kill, armor left) moves onto the dummy.
- **For now:** the lead's range map is the start of it. The test bench, sky panel, and fly mode stay test tools, refused on real match servers like the other test commands (owner OK'd, 2026-11-24).

## Good fight

A positive play rating: give a player a thumbs up for a good fight (owner, 2026-11-22). First pass (our pick):

- **When:** from the death screen, the spectating view, or the end-of-match screen, for anyone you fought or watched.
- **One each:** one thumbs up per player per match.
- **Positive only:** no thumbs down, so it can't be used to pile on anyone.
- **Shown** as a total on the player's profile, with the most recent fights.

## Anti-cheat

Cheaters are a real problem. The game uses Easy Anti-Cheat, free through Epic Online Services; it gets wired in later in the build ([Getting started](../planning/getting-started.md)).

## Sources

- [Esports Tales: PUBG field of view](https://www.esportstales.com/pubg/the-best-fov-field-of-view) (80 to 103, default 90, horizontal)
- [PC Gamer: PUBG's Training Mode (2018)](https://www.pcgamer.com/pubgs-training-mode-will-feature-a-shooting-range-racetracks-parachute-practice-and-more) (2 × 2 km, 5 to 20 players, ranges to 1 km, driving, parachute practice, item tables)
- [PUBG Wiki: Vehicles](https://pubg.wiki.gg/wiki/Vehicles) (seats and top speeds) · [Dexerto: PUBG vehicles](https://www.dexerto.com/wikis/pubg/vehicles/) (the full list)
