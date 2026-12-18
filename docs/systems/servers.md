# Servers

Three server types, taking the WARDOGS / Squad / Arma approach:

- **Official servers**
- **Community servers**
- **Private servers**

Seasons and collectibles only count on servers that follow the official ruleset. A server can change the map and a couple of other things and still count.

Hosting is still to be decided.

## Hits and lag

The server decides every hit ([game repo](https://github.com/DerrickSpartan1/br-game)), so at real ping a shot that was on a moving head on your screen can miss on the server, where the target has already moved on. The fix is lag compensation (owner OK'd, 2026-11-24, for the lead to plan):

- **What PUBG did:** in 2017–2018 much of PUBG's hit handling ran on the player's own machine, and players with high ping could gain from it, since they showed up late on everyone else's screen ([PCGamesN, early 2018](https://www.pcgamesn.com/playerunknowns-battlegrounds/pubg-server-tick)). Long-range hits failing to register was a known bug that PUBG was still patching in January 2018 ([PC Gamer, 3 January 2018](https://www.pcgamer.com/pubg-pc-patch-targets-hit-registration-lobby-crashes)). We keep the server in charge instead, so a cheat can't claim hits.
- **Rewind:** the server keeps each player's posed body for about the last half second. When a shot comes in, it rewinds everyone else to where the shooter saw them (the shooter's ping plus the view's interpolation delay) and checks the hit there, so what you aim at is what you hit.
- **A cap:** rewind goes back at most 200 ms. Above that, a high-ping shooter has to lead their shots, so lag never pays.
- **Behind cover:** the price of rewinding is that a target can be hit just after ducking behind a wall on their own screen. The 200 ms cap keeps that short.
- **How other games do it (planner, 2026-11-25, the owner's question):** most shooters rewind and differ mainly in the cap.
    - **Counter-Strike (CS:GO and CS2):** rewinds up to `sv_maxunlag`, 0.2 s (200 ms) by default, settable from 0 to 1 s ([Total CS](https://totalcsgo.com/commands/svmaxunlag)). Valve's older Source games such as Team Fortress 2 rewind the same way and accept being hit behind a wall as "an intentional trade-off" for fair shots; rockets, grenades, and flames there aren't rewound at all ([TF2 Wiki](https://wiki.teamfortress.com/wiki/Lag_compensation)).
    - **Valorant:** launched with a 200 ms cap, then cut it to 140 ms in patch 6.02 (February 2023), because player data showed 200 ms was too generous to high ping and low-ping players kept getting hit after reaching cover. Riot said players in low-ping matches would hardly notice, and high-ping players would have to lead more ([VALORANT Patch Notes 6.02](https://playvalorant.com/en-us/news/game-updates/valorant-patch-notes-6-02/)).
    - **Apex Legends:** rewinds with no stated cap. Respawn's lead engineer calls the server "a sort of time machine" and says being hit after reaching cover "can't be eliminated, only transferred" between the two players ([EA, April 2021](https://www.ea.com/games/apex-legends/apex-legends/news/servers-netcode-developer-deep-dive?setLocale=en-us)).
    - **Overwatch:** "favours the shooter" in laggy situations, except for movement abilities, which Blizzard changed to favor the player escaping more often; no cap was published ([PCGamesN, April 2016](https://www.pcgamesn.com/overwatch/cute-stickers-and-little-cups-help-explain-the-overwatch-netcode)).
    - **PUBG and Call of Duty:** we found no published rewind cap for either.
    - **For us:** 200 ms matches Counter-Strike's default and Valorant's launch number; Valorant's 140 ms is the tighter end. A battle royale has a wider spread of pings than a small competitive match, so 200 ms stays, as a setting the lead can tune after internet playtests (owner, 2026-11-25, [round 10](../planning/picks-archive.md#round-10-2026-11-25)).
- **Bullets in flight:** a bullet's travel time and drop are worked out on the server from the moment of the shot, with targets rewound only to the moment the shot was fired, so long-range shots still need leading.
    - **How PUBG does it (planner, 2026-12-17, the owner's question):** PUBG's bullets take time to arrive too. One player's write-up puts an AWM bullet at about 0.65 s to reach 500 m, so you aim ahead of a moving target and above it for the drop ([Medium](https://medium.com/@midopooler/does-bullet-velocity-really-matter-in-pubg-cba1d571ce6f)). As players describe it, the shooter's own PC works out whether the bullet hit, then the server checks that the hit was possible and sets the damage ([a player's post on Steam](https://steamcommunity.com/app/578080/discussions/1/1693785035804741990/)). So in PUBG you lead for the bullet's travel but not for lag, and the target can be hit just after reaching cover. We found no PUBG developer post that spells this out, and nothing on how its melee is checked.
    - **What that means for ours:** rewind gives the same feel up to 200 ms of lag: lead for the bullet's travel, not for your ping. The server still decides the hit. A swing has no travel time, so for melee the rewind covers only lag.
- **Melee and vehicles (owner, 2026-12-17, the lead's questions 110 and 112):** melee swings are rewound like bullets once gun rewind works, since a swing is aimed at what the swinger sees. This one is a trial, kept or dropped by how it feels in play: "It depends how it feels, we will try this". Thrown melee weapons, grenades and other thrown things are not rewound, like rockets and grenades in Valve's games above. Vehicles are rewound too once they exist, so a shot at a driver or a car lands where the shooter saw it. A swing hits everything it passes through ([Melee](gameplay.md#melee)).
- **When:** before the first playtest with friends over the internet ([To-do](../planning/to-do.md#for-the-lead-claude-code)); on the local network it hardly matters. That playtest now comes after the first milestone, a solo match against bots (owner, 2026-12-17), so the half-built rewind waits on the lead's side branch until then.

**Guns on a player (owner OK'd, 2026-11-24):** a bullet that hits the gun someone is holding passes through to the body behind it, as if the gun weren't there. Otherwise a raised rifle would shield the face in every fight, and how much a gun covers would depend on its model. Pans and shields still block ([Class items](class-items.md)).

### Rewind rules

The numbers above as a table, so the game's generator can read them instead of having them typed into code (planner, 2026-12-15, the lead's question 111). TBD stays a clearly named placeholder until it is measured.

| Rule | Value | Details |
| --- | --- | --- |
| Rewind cap | 200 ms | The furthest back a shot is checked; above it, a high-ping shooter leads their shots (owner, 2026-11-25) |
| Body history | 0.5 s | How long the server keeps each player's posed body; longer than the cap plus the view delay |
| View delay | TBD | How far behind the server a player's view of others runs (interpolation); added to the shooter's ping before the cap. Measured on a real server over the internet |

## Performance

The game should hold 60 FPS without hitches (owner OK'd, 2026-12-17).

- **Frame budget:** 16.7 ms a frame for 60 FPS.
- **How to measure:** on a packaged build, not in the editor. Play the same route three times and look at the slowest 5% and slowest 1% of frames, not only the average.
- **Tools:** Unreal's `stat unit` shows whether the game, draw, or GPU part is slow, and Unreal Insights shows what inside it.
- **First-use hitches:** prepare shaders ahead of time (PSO precaching), so the first shot or explosion of a match doesn't stutter.
