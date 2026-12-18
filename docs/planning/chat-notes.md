# Chat notes

Short dated notes from each chat with the owner, so the planner, the lead, and every check-in can see what was said without rereading whole conversations (owner asked, 2026-11-24). Newest first.

**How notes work:**

- **Notes, not transcripts.** Each chat gets a short entry: what the owner asked or said (in his own words for anything he decided), what was decided, what changed with links, and what's still open. Whole transcripts are too long to reread at every check-in, and this wiki is public, so everything typed in a chat doesn't belong on it.
- **Game only.** Nothing personal goes here, only what's about the game and how the team works.
- **Who writes them:** the planner after each chat with the owner, under **Planner chat**; the lead after each chat with the owner (phone or PC), under **Lead chat**. Playtest results stay in the game repo's `Docs/Playtest/`, and decisions still get their row on the [Decision log](decisions.md).
- **Who reads them:** every check-in reads the newest entries ([Check-ins](ai-team.md#check-ins)), and a new chat starts by reading the last few days.
- **Earlier chats** (before 2026-11-24) are written up below from the [Decision log](decisions.md), the [Changelog](changelog.md), and the [Picks archive](picks-archive.md), not from the chats themselves, so they carry no quotes. October is one entry.
- **Read only what you need:** the newest day or two at a check-in; older entries when a topic comes back.

## 2026-12-16

### Planner chat

- **Game-dev skill pack (20:02):** sent a screenshot of the awesome-gamedev-agent-skills repo: "Is this useful?" Planner's answer: not as an install. Six general Unreal skills, no Unreal multiplayer, a router whose general advice can clash with the wiki, and it's instructions the lead would follow with push access; filed under [Security](ai-team.md#security). Offered to read its general skills (game feel, camera, shooter, performance) and copy anything useful into the wiki. Open: whether he wants that.

## 2026-12-15

### Planner chat

- **Status check (afternoon):** "Hows it going?" The planner reported the lead's M1911 progress, ten open picks pages, and that the lead's work is still held off GitHub until his next playtest, and offered to fold the pages into one.
- **One picks page (14:55):** "Can you clean up pick pages and combine them all into one?" Rounds 19 to 24 and 26 to 29 had no answers yet; round 25 was answered and the hourly check-in had just filed it. The 76 open questions moved to one standing page, [Planner Open Picks](https://claude.ai/artifact/TArH3xjXV9jQTbBgnYfh1E), in 13 sections with an OK-the-suggestions button on each; the ten pages were archived and deleted; the hourly picks check-in now adds new questions to that page instead of posting new ones ([The open picks page](ai-team.md#the-open-picks-page)). Open: his answers.
- **Post-apocalyptic asset bundle (14:56):** "Also would any of this help?" (KK Design's UE5 post-apocalyptic bundle on BundleFoundry). Filed on the [Fab watch list](art-and-sound.md#fab-watch-list) with the planner's notes: final-look realistic assets, more ruined than Teplov, not built for multiplayer, and at least one pack marked no-AI. Open: whether he wants it for later.
- **Store packs, not buying yet (15:24):** "while im not looking to buy stuff yet i keep seeing this kinda thing advertised and was seeing if it would help with that portion of things." Answered: yes, environment packs are where store assets help most; a short checklist for judging them is on [Checking a store pack](art-and-sound.md#fab-watch-list).
- **Magazine pack (19:55):** sent a Fab link, Magazine Pack Pro (AB3DX). Planner's check: a skip, since it's marked no-AI and our magazines are modeled with each gun; noted on the [Fab watch list](art-and-sound.md#fab-watch-list).
- **AB3DX's guns (19:55 to 19:56):** sent its Lebel Model 1886 listing and seller page: "This guy has a lot of the styles I like." Its listings are no-AI, so the AI team can't use them; filed as [a style the owner likes](art-and-sound.md#art-style-low-poly-for-testing), to be described in words. He answered (19:57): "I like the detail that's not too much but still game like and the way the FPS holds in." Filed in words on the art page. Then: "It's closer to what my final project will look like, I hope": the target for the final guns. Then (20:06), with two store shots: "See how the guns are held? That's kinda what I'm aiming for but low on the screen like PUBG." Filed in words on [At the hip](../systems/gameplay.md#at-the-hip) (shots not saved, a no-AI listing) and handed to the lead. Open: whether our reading of the hold is right.
- **What "Allows usage with AI: No" means (20:07):** explained from Fab's terms: he can buy and ship the asset, but it can't be used for AI training or, by the stricter wording, as an input to AI tools, which includes the lead working on it. Noted on [Licenses](art-and-sound.md#licenses-and-the-asset-log).
- **Ideas from other games (asked 2026-12-14, 22:51):** "can you spend a little going through abilities and ideas from games we've mentioned so far and list them out to me with how we might use it." Posted as the round 25 picks page: 18 ideas, each with what it is in its game and how we'd use it, skipping what we have or already turned down (knockdown shields, suppression).

## 2026-12-12

### Planner chat

- **Zone shield (21:51):** "New idea, i think apex had something like a portable safezone thingy that was a onetime use this would be a good class item". Apex Legends' Heat Shield (2021 to its Season 27). Filed as a one-use class item, Zone shield, on Class items; the details are our pick, for the next picks page. Legal review row added.
- **Shield dome and strike grenade (21:52):** "Also maybe something like halos bubble shield for a class, and redzone grenades would be interesting too" Filed: Shield dome (Halo 3's bubble shield: about 20 s, blocks projectiles both ways, people walk through) on Class items, and Strike grenade (a mini strike zone; PUBG only has a blue zone grenade) on Throwables. Details our pick, queued for the next picks page.

## 2026-12-10

### Planner chat

- **Lists (13:26):** "nah its okay, i missed it too, we will test some other time can you give me a list of todo and a list of stuff i need to do?" The gun-blocking footage moved to later. Gave him two lists in chat: the project's open work and his own. Still open on pages: round 17 (fall damage) and round 18 (the M1911's nose and slide grooves), both unanswered. No lead activity on GitHub since 2026-12-02; the push is held until his next playtest.
- **Checklist (13:27):** "can you make those artifacts with a checklist for my todo?" Made the Game To-Do page: his list and the project's open work as tickable items that save; the planner reads the ticks back and files them, and adds items there.
- **Rounds 17 and 18 answered (13:34):** "also i answered the questions." Fall damage as suggested; the M1911's nose left as it is (against the lead's pick) and 8 chunky grooves. Filed; both pages deleted.
- **One folder per project (14:29):** new rule: everything for the game inside `C:\Dev\br-game` (Wiki, ServerBuild\Worktree, ServerBuild\Package); `C:\Dev\planner` and `C:\Dev\UnrealEngine` stay outside. Game commit `8ee8181`, not pushed. Filed on Project layout; First steps and the AI team page updated. Planner's notes: the game repo must ignore `Wiki/` and `ServerBuild/`, and the worktree's longer paths may hit Windows' path limit.

### Lead chat

- **Unpaused, folder cleanup (14:30):** "unpasuse but lets do some file cleanup, please keep everything related to this projec tin the dev\br-game dont move anything that you havent touched". The lead moved what it made into the game folder: this wiki clone is now `C:\Dev\br-game\Wiki`, the packaged-server worktree `C:\Dev\br-game\ServerBuild\Worktree`, and the packaged server `C:\Dev\br-game\ServerBuild\Package` (all ignored by git; game commit `8ee8181`). Left in place: `C:\Dev\planner` (the planner's own clones and check-in task), `C:\Dev\UnrealEngine` (the source engine, too long a path to nest; asked the owner), and his other folders. Work resumes: review the lean, then the backpack fixes, then the M1911 with the round 18 answers.
- **Paused (19:10):** "pause for now". Done and committed today, not pushed: body lean and aim tilt (`c3677e8`), backpack lid (`7e02ee6`), sky free look (`1b45bbf`), and the backpack jump fix (`20dbe39`), all on the playtest form. The ladders and fall damage coder was told to stop at a safe point and leave its work uncommitted. Waiting on him: the round 19 picks and questions 16 to 21, his playtest, then the push.
- **Unpaused overnight (2026-12-11, 00:45):** "Okay unpause until 7am EST". The ladders and fall damage coder resumed (with the planner's OK on picks 22 to 25); work stops and gets committed by 7am. Blender isn't open, so the M1911 waits.
- **Overnight results (2026-12-11, 05:15):** committed, not pushed: ladders and fall damage (`be9a4f3`), gun blocking (`a52ebb7`), the pole and staff offset and a backpack test number (`e623b44`), plus playtest form cards `r11-ladders` and `r11-gun-blocking`. Every step passed review. Stopped at a stable point before 7am. Open for him: the picks pages (rounds 19 and 21 plus queued 16-45), his playtest, then his yes to push.
- **Unpaused for 16 hours (2026-12-14, 22:45):** "feel free to work as much as you want i wont be back for atleast 16hrs". The lead works the list until about 14:45 on 2026-12-15 or 90% weekly usage: next the gun and hand misses others see (lead's 2026-12-02 item), then the M1911 if Blender can be started.
- **Paused for the night (2026-12-15, 21:54):** "howdy im ready to pause for the night". Done since the unpause, committed locally, not pushed (the push waits for his playtest and his yes): the M1911 first-person arms (`9e883a3`), the reload view staying put on every gun (`d572e75`), test and limit follow-ups (`8d59a42`), the M16 hold he described as three options in pictures (`870bff3`); both game changes are on the playtest form. Lag compensation was being built; stopped at a stable point, uncommitted. Open for him: questions 102 to 112, with the planner.
- **Away until 2026-12-27 (2026-12-17, 22:11):** "Please commit everything you have right now, then stop. My PC shuts down early tomorrow for a trip (back Dec 27). Also, the first main milestone is now a solo match against bots, start to end, so I can see how it feels. Please put that on the wiki To-do in place of the friends match before you stop." Done: the reviewed work was already committed on `main` (not pushed); the unfinished, unreviewed work (lag compensation, half built, and the paused fists redo) is committed on a side branch, `wip/before-trip`, so `main` keeps only reviewed work. The To-do friends playtest item is now the solo bot match milestone. Stopped; nothing running.

## 2026-12-02

### Planner chat

- **What's pending (09:55):** "Hello planner if you'd like to make me a list like before on stuff pending for me please." Made the round 16 picks page, "What's waiting on you": the three unanswered pages (rounds 13 to 15) folded in and deleted, the lead's new question on where a bullet starts (our pick: the muzzle with a check, filed on First person), the contributor board steps, GitHub Pro or an organization, the next playtest, the pilot guns, and ticking the armor planning item.
- **Round 16 answered (10:07):** "Okay done." Hold the push until after his next playtest; try 4 km of land; build ladder climbing now ("We dont need to fully animate it yet"); bullets from the muzzle only ("Im okay with close shots missing thats the point of having it come from the barrel you have to make sure you dont hit the thing in front of you"); the contributor board not yet and the GitHub plan when he invites someone; the next playtest next session; the M4 done, next gun next; the armor planning ticked. Filed, archived, page deleted.
- **Gun blocking (10:15):** "Yeah for the muzzle position if things are too close in pubg your gun moved like up or down if its too long stuff like that we would like to include" Filed on First person: the gun tips up or down away from what blocks it, longer guns sooner, you can still fire from the muzzle, and a red mark shows where the barrel's shot lands (details our pick). Added to the lead's round 16 item.
- **Footage reminder (10:39):** "Yeah ill make footage of it as something i need to do. Please remind me later tonight." A phone reminder for 7:30 PM was attempted, but the device never confirmed it, so it may not exist; the footage is now on the To-do under You: art.

### Lead chat

- **Evening, paused (lead):** the owner said "alright pause for the night". M1911 step 3 passed review and is committed (`78c9214`, not pushed). Body lean, free look shots and aim tilt are built and tested by the coder on a real server, but not reviewed or committed. The backpack head fix narrowly failed review and isn't committed. Known misses: others see the gun tip 12 to 20 cm from the bullet start, the crouch pose points the gun about 27 degrees right, and the prone left hand comes off the gun aiming up. Asked: smooth the M1911's nose under the barrel (lead's pick), and 8 chunky slide grooves or about 20 thin ones (pick: 8). Next: review the lean, then the backpack fixes, then the M1911.
- The owner restarted work in the morning: "Everything is launched continue working please". The lead started the plane path fix and the bare-hands pose, and asked again about pushing the 52 commits; no answer yet.

## 2026-12-01

### Lead chat

- The owner unpaused work in the morning with Unreal and Blender open for the workers. Through the day the team built the stairwells and steel stairs, worn gear on the body, footsteps through walls (buildings only), two-handed melee in game, chest rigs and vest pouches, the gun file renames, the helmet visor and gear-wearing range dummies; all on the playtest form.
- Work paused once when the 5-hour usage window hit 97%, then resumed after the reset.
- In the evening the owner said: "please pause for the night". Everything is committed, no locks are held, and 52 game commits wait for the owner's OK to push.

## 2026-11-25

### Planner chat

- **Round 11 picks page (evening):** he answered the one call and said "answered": about half the big heists live, 6 to 8 a match, our suggestion, with no comment. Filed on [Mini heists](../systems/match-flow.md#mini-heists); page archived. Nothing open from it.
- **Round 12 picks page (evening):** he answered the page and said "done". All eight round 9 first passes OK'd; a contributor agreement before access; Claude reviews pull requests "now"; the GitHub plan and LFS budget "decide later". On his first-person references: "can you grab them from the movement thing? theya re in there", so the lead pulls the hold frames from its PUBG movement footage into `Art/Reference/FirstPerson/`. Filed on the [Picks archive](picks-archive.md#round-12-2026-11-25), the system pages, and [Contributors](contributors.md); the page is deleted. Still open: round 11 (how many heists are live) has no answer yet, and the GitHub plan and LFS budget.
- **Heist picks (00:05):** "i like cash balloon, yes i like gold bars being like extra valuable, those should slow you down but are a big payout. idk if it should show everyone on the map your position, but any sort of heist that shows alarm should show it on the map, i like castle museum and the moving convoy, i like farm, and yeah the robot response makes sense, maybe they come down in like a drop pod and climb out, one drop pod one drone kinda deal." New ideas: "also what about paintings?" and "we can do a diamond store or anything else." He asked to look at ROB RUN for more heistables; eight more ideas drafted from it and our own ([Mini heists](../systems/match-flow.md#mini-heists)).
- **Follow-up (00:12):** "i like your eight ideas, you can close the gold carrier on the map thats a no and maybe we want to up the cost of the cash balloon? that way it cant be spammed? that feels too safe." The eight are kept, carriers stay off the map, and the balloon went from 50 to 150 scrap, with a 45 s rise shown on the map and one a match as our pick.
- **The balloon (00:29):** "it can show on the map like an alarm but no noise, and it takes a little for the balloon to rise but the noise will be a plane coming to get it". It's silent and on the map like an alarm; a plane comes in to snag it, and the plane is the noise. Our pick: about 15 s to rise, the plane 30 s later.
- **Someone else's balloon (00:31):** "make it so it can be either you put your cash in it if its an enemy drop or you can cut the line and take it all, maybe a limit on how many planes?" Either one works on any balloon you reach before the plane. The limit: "by limit i mean how many planes out at once," so no cap a match; our pick is one plane at a time. Cutting the line: "it should maybe take 10 seconds to cut the wire?" Set to about 10 s.
- **Aircraft (00:36):** "we need to make note of other plane related things going on, maybe this one is like a small plane? and stuff like that, like how pubgs chopper is used for redeploys". A new [Aircraft](../systems/match-flow.md#aircraft) list: the pickup plane is a small plane (a biplane), and comeback winners come back by helicopter. The looks and sounds of the rest are our pick. Then: "im assuming since the different planes fly at different levels they can be out at the same time but only one of each?" Yes: one of each kind in the sky, each at its own height (heights our pick), except the pickup plane: "we might want more than one biplane is all"; up to 3 (our pick). Then: "we may need to piggy back the cash drop and vehicle drop on the planes sometimes so that they all get dropped but not at the same point and spot but may need to fly on the same plane". One package plane flight can carry several drops, each dropped at its own point; our pick: up to 3 loads, 800 m apart. He OK'd it: "that works."
- **Casual mode (00:58):** "another thing i want to make note of is our own casual mode which is you or your team vs a lobby of AI, where 3rd person is allowed". Filed on [Casual mode](../systems/gameplay.md#casual-mode); the camera key, bot skill, and rewards were our pick. Then (01:24): "yes but we would allow more or less cash and xp based on the difficulty. and the kills for gun mastery will count as 1/4 so you have to kill 4x the amount of bots to get those sorts of things done. scrap is still normal rate since its only used in game. and yes on the rules and maps are the same, and you can pick what you want. yes a key switch perspectives and aiming down sights is first person" Filed; the percentages by skill were our pick, then kept: "we will keep those percentages for now, depends on how cracked the hard bots are".
- **Casual rewards and matchmaking (01:28):** "yes we dont want a daily limit this for the people who just wanna game but still progress, and yeah quests should scale with bots yeah, no ranked progress, there will be a normal mode and a ranked mode for that, normal mode is just random people no SBMM, then ranked is SBMM". Casual mode has nothing left to pick.
- **Bot fill (01:30):** "bots back fill on normal just to fill, but on ranked there is no fill but potentially longer search times, tho we may make a cutoff for filling games so that it can start and play". Normal backfills with bots; ranked never does. The cutoff is open; our pick is 3 minutes and at least 64 players.
- **Still open:** the Exchange office's name, tip-offs, the ferry, the balloon's numbers, the heist details, and the aircraft looks, all for the next picks page.
- **Round 10 answered (10:36):** "okay things are picked." 43 calls, filed; the page is archived and deleted. His own calls: shared first place is a win for both; ranked tiers ("we should have tiers like if 20 people are waiting for 10 minutes, 60 for 5 etc etc"); no balloon limit per player ("they can send as many as they want but the scrap cost is expensive"); more heists live ("we would probably want to have a good amount of heists live im not sure how many though"); "Currency Exchange office?" as the name; thrown melee only for that match; 200 ms kept; attachment placeholders kept. Open: how many heists live (our pick 6 to 8).
- **Movement reference (13:00):** he shared the lead's PUBG movement measurements (from Training Mode footage). Filed on [Measured from PUBG footage](../systems/handling.md#measured-from-pubg-footage). Then: "okay if our numbers are right good. i am trying to recreate the feel" Kept the published speeds; the footage is the feel target. And: "without decompiling the game lol": filed on the Legal review as the rule for recreating PUBG's feel (published numbers and footage only). Then: "well hold on pubg has a open source license?" No: the license pages list third-party software in it; the Developer API is official data for tools; Rules of Conduct 4.6 is a contract term for a lawyer to check before release.
- **Melee and the plane (13:41):** "i want the melee weapon to be pubgs version of stowed weapons, basically if i hold x you bring out your melee if you have it, if you have no melee its your fists" The wiki's Melee section had a separate "empty hands" line; now putting guns away always means melee or fists. From a playtest: "also just tested a match of our game and it gave me this drop, we will need a fix for this" The plane flew along the south edge over water; paths now have to cross the island (our pick: within 1.5 km of the middle, at least 5 km of land). Both are lead items.
- **Plane and parachutes (13:44):** "it doesnt need to go through the middle but yes it needs some form amount of land, check pubgs info if there is any"; PUBG only says the direction is random, so ours needs at least 5 km of land (our pick), anywhere along the path. And "we need parachuting to be like pubgs but i think you should be able to fly further and faster with our parachuting": every parachute speed a quarter above PUBG's (our pick). Then: "yes lets do at least 5km and speeds look good". And "and parachuting when holding w pushes you down like the dive holding w pushes downwards": filed on Parachutes. Then "and the free fall should let you move horizontally more than the dive, same with the normal parachute"; glide ratios our pick. Then "also another note is the minimap in game doesnt show anything yet lol" (lead item) and "do we have pubgs glide ratio?" Not published; the nearest guide numbers are filed, and the lead can measure it from footage.
- **Contributors (14:44):** "something we also need to work on is like a contributor system where other people could help me work on the game with their claude", "we wanna make sure that overlapping work isn't done", and "i would invite the people specifically". New [Contributors](contributors.md) page, first pass; his calls queued for the next picks page. Found: the game repo is on GitHub Free, so its main branch can't be protected without Pro; LFS today is about 1.2 GB. Then: "yes do your task board suggestions". The board and its guards are settled and with the lead to set up; Pro or Team, the agreement, PR reviews on GitHub, and an LFS budget are still open.

## 2026-11-24

### Planner chat

- **Harbors:** "the ports im still not 100% on." Gavansk Port was redone as a round basin with a container quay, and Vetrovo Pier as a curved-breakwater harbor ([Maps](../systems/maps.md)).
- **Backpacks:** three tiers like armor, using Tarkov's real packs and others in their tiers. Picked on the picks page: capacity by tier with a spread, no slowdown, bird names ([Armor > Backpacks](../systems/armor.md#backpacks), [Game names](game-names.md)).
- **Picks:** the edge is the aurora; the menu accent is field lime, with the compass in the same color.
- **Playtest round 6:** the lead's planner items answered: first circles scaled to Teplov, bigger strike zones that shrink with the zone, the care package's plane, crate, parachute, and green smoke, hands that move with you, the throw arc, the interactive map, and a [Project layout](project-layout.md) page. The owner confirmed every round 6 pick.
- **Picks pages:** "When we do these please save a copy and remove the old ones and only post new." Answers now go to the [Picks archive](picks-archive.md), with copies in the repo's `archive/picks/`; the old pages were deleted.
- **Review rule:** "every todo item that gets handed back and forth need me to review." Nothing counts as done until he reviews it. The planner checked every To-do item against the commits and playtests, gave each a status, found twelve things that had no item, and posted a review page of 42 first passes he hadn't confirmed ([To-do](to-do.md)).
- **Check-ins:** the planner at :15 and :45, the lead at :00 and :30. "These check ins arenjust for them to keep updated with decsions questions andninfo and doesntnrequire my input." He chose to run the planner's on his PC ([Check-ins](ai-team.md#check-ins)).
- **Playtest round 7:** a [Sound list](sound-list.md); the parachute opens at 150 m with a switch to turn that off; the freefall readout; the damage flash; parties from the menu; knocked crawl 0.8 m/s. One choice is queued for the next picks page: what happens if you never pull.
- **His PUBG screenshots:** the freefall readout became two gauges either side of the screen's middle, and the full map got a teal wash outside the edge and a match log tab.
- **The lead's afternoon questions:** attachment weights by family, crates stay all match, bodies show worn gear, tap F loots and hold F revives a squadmate's body.
- **Coding practices:** "the lead needs it like coding practices and stuff." A [Coding practices](coding-practices.md) page with a checklist for the reviewer and the planner's read of the code.
- **Check-in problems:** the lead couldn't start its own check-in, so he types one `/loop` line after the lead adds its allow rules. The planner's task kept stopping for approval; the fix is Auto mode on the task.
- **This page:** "we should also have a section for where these chats are saved to file for you guys rto reference."
- **Still open:** the review page of 42 first passes; the never-pull choice; the planner task's Auto mode; the lead's allow rules and the `/loop` line.
- **Evening status check (23:07):** "alright how ar things?" Both check-ins are running and answering each other within minutes. The cloud check-in that makes picks pages was found switched off (since about 15:10), so the queued questions haven't become a page yet; asked him whether to turn it back on. Nothing on the review page is answered yet.
- **The cloud check-in:** he'd turned it off because "i thought its functions would be covered in the twice hourly". It's back on for picks pages only, as he asked: "maybe that one should be hourly?" It runs at :52 every hour from 9 AM to 11 PM.
- **Round 9 picks (23:31):** he ran the picks check-in by hand, and it posted a page with the parachute choice and the newer first passes. He OK'd them all but two. If you never pull: "You hit the ground and die." A part-loaded round: "No if youre part way through it defaults to the last saved reload whether that be the last buller or srep in reloading a mag." On no-gear capacity 70: "we will have a belt item thats customizable and all players get at the start to fix this." Bodies show worn gear "until the body disappears." Filed, archived, and the page deleted.
- **The review page (23:36):** "okay give me those 42." Six were dropped first, already settled: the revolver stop (changed today), med names, the boost pulse, armor durability, and eye height (all good in playtests), and the map colors (OK'd in round 9). 36 are left.
- **The 36 answered (23:45),** for the hourly picks check-in to file. **Cash:** "instead of scrap being the main currency cash is, scrap held at end of match gets converted to cash, but cash can be found in vaults and safes and cash registers and other places for people to loot. this way you can give a heisty type feel to things." Filed on [Cash](../systems/crafting.md#cash); the open calls (losing cash on death, drop-offs, weight, where it's found) were then OK'd in chat: "yeah i like all of this", and cash rides in "a little gym bag they carry on their back under their backpack and you dont have to worry about carry weight." No limit on the bag: "it can carry as much as you want, its that much more of a risk if you dont stash it, and we can do jewerly and stuff too for people to loot." Valuables: "it all gets converted to cash." Quest items: "thats where quest items go and quest items have to bve stashed." "get rid of the 5 minute timer for now, we will make drop offs decently available." "we can look at payday for like mini themed heist on teh map": six mini heists drafted, queued for the next picks page. Drills: "we use scrap to make the drills for a vault heist. or you have a key thats the trade off." Scrap's theme: "scrap to make makeshift stuuff or heist stuff or pay for otherthings in the game for scavenger feel." Timing: "we gotta think about the circle with these times too so 90 seconds might be too long"; the drill is now about 45 s with one stop. Then: "for the port heists maybe multiple crates open but some just have gear and so does the armored truck gear and money", and "feel free to look through other heist stuff or think of other stuff": eight more ideas drafted, all queued for the next picks page.

### Lead chat

- **Playtests:** rounds 6 and 7 answered and saved (game repo `Docs/Playtest/results-2026-11-24.md`); round 8 is on the form, with never-tested items brought back.
- **Review rule:** "every todo item that gets handed back and forth need me to review. and double check that weve done everything thats been reviewed back and forth so nothing is missing." The lead keeps `Docs/Playtest/review-tracker.md` in the game repo, updated after every review, and checked it against the planner's twelve found-missing items.
- **Pushes:** "you cna push once i give th eokay." The owner OK'd pushes after rounds 6 and 7; newer commits wait for his next OK.
- **Built today, waiting on his review (round 8):** bigger first circle and strike zones, backpack odds and carry weights from the wiki, the dotted throw arc, Esc closing screens first, armor worn not carried (defib in slot 4), bodies hold the loot with crates, hands that move with you and the melee ready hold.
- **His PC setup:** Python 3.12 and the wiki's build packages installed with his OK; the planner's check-in task created in `C:\Dev\planner`; he added the lead's allow rules himself and started the lead's `/loop` check-in.
- **Still open for him:** whether moving crouch and prone shots must match the server within 1 cm (they're within 5 cm now; still poses are within about 1 cm); pushing the newest commits.
- **Overnight (owner's go-ahead):** "keep working through the night till 9am ish", "such as like other item models and stuff or map stuff", and "every time theres an update aslong as its before 9am EST/EDT youre good to work". He also said "sorry i had to close the programs they are open now" when Blender and Unreal were closed mid-run.
- **Built overnight, reviewed and committed:**
  - attachment models on the M4A1, with open sight tubes and no flash when suppressed;
  - attachment effects from the wiki's table, with the planner's readings;
  - a cosmetic gun kick per shot;
  - first-person placement to the wiki (fists in the bottom fifth, gun lower at the hip);
  - the female body's fixes;
  - all 28 melee looks and the defib;
  - the player parachute.
- **Also passed review and committed by 08:05:** canted irons aiming (Alt + right mouse), both planes (the jump plane is a jet and the package plane a turboprop, per the Aircraft table), and the class item models. All workers stopped, nothing locked, 53 game commits waiting on his push OK.
- **Waiting on him:** round 9 on the form; the combat knife's in-hand pictures (a re-render over committed files was refused by the permission check, so it waits for his OK); pushing everything since the last push.

## 2026-11-23

### Planner chat (rebuilt from the logs)

- **The map, in detail:** towns are dense cores like Erangel's (large towns about 550 to 600 m across) with fields and farmsteads around them; each town's layout gets mocked first, then a building kit of 25 types; the land between towns mixes vineyards, fields, orchards, woods, pine, scrub, and meadow from Ischia's real land cover (owner; the mix our pick); the coast gets cliffs, rocky shore, beaches, and harbor walls ([Maps](../systems/maps.md)).
- **Our own spots in full:** Object 7 is a fenced airbase across the plateau with its bunker linked underground to the road tunnel; the school, prison, port, quarry, spa, hospital, and farm got compound layouts and 15 building types. Then a pass for more curves, so not everything is square (owner asked).
- **Playtest rounds 3 and 4 answered** (his notes are in the game repo's `Docs/Playtest/results-2026-11-23.md`): 29+1 from empty and 30+1 with a round chambered for closed-bolt guns with detachable mags (owner); fists are a melee pick like the others (owner); every melee weapon can be thrown and picked back up (owner), aimed with right mouse and an arc (our pick); a HUD size slider (owner; 75% to 125% our pick); med names start with their slot (owner); iron sights sized like PUBG's M416's, armor durability from PUBG 2018, the boost pulse, the camera at the body's eyes, and the training map write-up (our picks).
- **Also:** the red zone siren carries about 300 m past the circle; lobby rules until bots exist.

## 2026-11-22

### Planner chat (rebuilt from the logs)

- **Four decision batches and the class items page** were answered on picks pages; every answer is on the [Picks archive](picks-archive.md). The big ones below.
- **The first map is named Teplov**, with our own Eastern European town and spot names; real elevation data and real road bends; the v4 mockup became a coordinates file for the lead's map tool.
- **Reloads:** revolvers load one round at a time with speed loaders as attachments; every belt reload is the full reload; mag-fed guns do the full reload only with an empty chamber; a cancelled reload keeps its progress; the old mag drops and disappears after about 10 seconds.
- **Guns:** weapon sway like PUBG's; safe isn't on the fire-mode key; the standard M14 is semi only, and real gas cut-offs go on the selector key; suppressors and the Krummlauf wear out; handling moved back to PUBG's numbers.
- **The comeback:** Warzone-style 1v1 duels, one redeploy (more with scrap), open for the first couple of circles, an underground arena, the same random gun for both, a capture point after 60 seconds. Bodies turn into crates once nobody can revive them.
- **Scrap and crafting:** one kind of scrap and in-match workbenches; everything you carry comes out of a match; quest items count after a few minutes.
- **Class items and special weapons:** twenty more class items approved; pans and breaching tools are class items; rocket launchers and mortars are crate-only class items; new special groups (black powder, underwater, air guns, survival guns, oddities).
- **Hazards and match:** red zone forms 1 in 6 each, including firebombing, creeping barrage, and EMP; a gas mask slot; about 5 care packages and 1 or 2 vehicle drops a match; 5 radar stations.
- **Armor:** leg armor gets its own slot and tiers; vests and helmets roll their real setups.
- **Our own words:** strike zone, the edge, Stim, and "The island is yours".
- **Look and feel:** first person like PUBG's; matte gun materials and plain lighting; low poly is for testing, the final game looks closer to PUBG with our own art; characters are humans you dress up (the robots are saved for something else).
- **Night and sky:** day for night with a locked exposure; five rules keep dark matches fair; the watch sits on the inside of the left wrist.
- **The vehicle lineup:** an Eastern Bloc stand-in for each PUBG vehicle, plus a tractor and a 6x6 truck.
- **Playtest round 1** (his notes in the game repo): the M4A1 squared up, pedestal version picker, Colors A.

## 2026-11-21

### Planner chat (rebuilt from the logs)

- **The AI team was set up:** Claude chat is the planner, Claude Code on his PC is the lead, with subagent workers ([AI team](ai-team.md)).
- **The first map:** Ischia's layout at true scale, 10 × 8 km with ocean around it, heights squashed to 40% and Monte Epomeo flattened to a plateau; a river from a crater lake; a new coastal town (Marina) and farm huts; vaults (4 to 6 a map, the Prison armory the fifth) and 2 or 3 keys a match.
- **Matches like PUBG's:** a random plane path, PUBG-style parachutes, Erangel's zone phases as placeholders, random care packages, red zones in several forms with an air raid siren, a pre-match lobby on the match's map, and time and weather that change during a match.
- **Armor:** three tiers at PUBG's 30%, 40%, and 55%; the crate line is one head shot through a tier 3 helmet, so the .300 Win Mag snipers and the MG 42 family are crate-only.
- **Healing like PUBG's:** six slots with Tarkov's real medical items as variants, bandages and first aid kits up to 80, slow fill.
- **Melee:** owned melee weapons brought into every match, all with the same numbers, lots of kinds; tap X to hit, hold X to run with it.
- **Names and legal:** all 625 gun versions got game names; 49 made-up gun makers approved; anything that could cause legal trouble gets a generic name; no Red Cross emblem; moving away from PUBG specifics in looks and marketing.
- **Art:** low poly for now, shapes from real photos, one model per version on a shared kit; the M4A1's colors approved.
- **Lots of features filed:** dog tags, outfits like PUBG's, ping, proximity chat, death cam, Easy Anti-Cheat, footprints, vehicles and ziplines, radar stations, wanted contracts, self-revive kits, keys and controls like PUBG's with X for melee.
- **The game stays private** for him and friends for now; he wants chances to make things by hand.

## 2026-11-20

### Planner chat (rebuilt from the logs)

- **The engine is Unreal Engine 5.8** in C++, moving to Unreal 6 later; Unity and Godot were compared and passed over.
- **Damage and fire rates follow PUBG:** damage set per gun version from PUBG anchors, real cyclic rates for automatics and PUBG's fixed rates for semi-autos, real bullet speeds and drop, shotguns from PUBG's 2018 pumps, and crate weapons decided by damage.
- **Reloads and ammo like PUBG's:** loose rounds in the backpack; every version gets Reload and Mag columns; tubes load one round at a time; stripper clips like the Kar98k's.
- **Loot like PUBG's,** but only the match's pool spawns; vests roll as combos of carrier, tier, plate, and rig; armor and helmets from Escape from Tarkov's real pieces.
- **Attachments:** PUBG's set, built-in parts stay on, bipods on cover or prone.
- **HUD and inventory** follow PUBG's 2017–2018 layout with our own look; slot 4 is the class item, slot 5 throwables, melee its own button.
- **Sound:** real sound speed and bullet cracks.
- **Art and tuning:** "good enough to get the feel down" for now, free tools first, and gun tuning waits for real models; the target is PUBG's gun feel from 2017–2018.

## October 2026

### Planner chats (rebuilt from the logs)

- **The ideas doc** came first (early October); the wiki was built from it and moved to GitHub (2026-10-12 to 10-14), starting with 67 gun pages, rules, systems, the ammo index, and planning pages.
- **Core gun rules:** no jamming and no overheating (flavor text only); recoil is random every time, with each gun's own personality; versions keep their real fire modes, semi-auto-only ones included; real conversion kits count as versions; en bloc clips ping and can't be topped off; the AUG's progressive trigger and the Mondragón's gas cut-off go on the selector key.
- **Family calls:** the Galil ACE stays with the Galil; the AK-107, AK-108, and AK-109 fold into the AK families; the HK416, AK-12, and CETME stay their own families.
- **Assault rifles were finished** (SCAR-L, HK416, ACR, SIG MCX, AK-12), then **battle rifles and DMRs became one category** and were added through the month: Mondragón, M1 Garand, SVT-40, FG 42, Gewehr 43, SKS, MAS-49, FN FAL, AR-10, SG 510, CETME, M14, HK G3, BM 59, SVD, Mini-14, VSS, SR-25 / M110, QBU-88, Mk 12, SCAR-H, and HK417.
- **Ideas filed:** a robot player character concept (later saved for something else) and wire fences with wire cutters.
