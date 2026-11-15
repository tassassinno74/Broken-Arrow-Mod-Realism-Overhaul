# Changelog

All notable changes to Broken Arrow Realism Overhaul. Texts and translations are made with AI tools.

## 6.6 (November 2026)

**Built for Broken Arrow 1.2.2.** Needs MelonLoader 0.7.3. Every player in a lobby needs 6.6: an older version shows **Wrong version**.

**Update from 6.5:** close the game, replace `Mods\BrokenArrowRealismOverhaul.dll` and copy the `RealismOverhaul_Vehicules` folder into the game folder, as before (let Windows replace the files). Keep MelonLoader 0.7.3 and the other folders as they are. Your decks are kept.

### Crashes and stability
- The game no longer closes in the Arsenal while it prepares the base game's wheels of some vehicles (PLL-05, WZ551, ZBD-09...). This fault was also in 6.5.
- Precision strikes: the mod no longer touches them at all. They are the base game's own.
- Two functions that could close the game are replaced by the game's own code: the texture of the fog banks and the moving parts of the 3D vehicles.
- The low-flight control of aircraft checks everything before it acts; at the slightest doubt, it leaves the aircraft to the game.
- The mod no longer sets any of its hooks during a battle: those it used to set mid-battle are now set once, when the game starts.
- After the game closed unexpectedly, the mod writes a short summary at the next launch (`PLANTAGE_<date>.txt` in `UserData\RealismOverhaul_Sonde`) and puts it at the top of the file to send.

### AI commander
- Logistics Front: it is less passive. It sends its tanks from the start, buys its air defence only once it has seen an aircraft (or after 8 minutes), defends its base before it is invaded, keeps a reserve that follows the line and pushes again after 5 minutes without action.
- It no longer crowds onto its lines: its vehicles keep their distances (100 m when stopped, 50 m in a full assault, 50 m for trucks) and gather 1,000 m behind the line, under cover.
- It no longer sees through smoke.
- Its aircraft no longer take off towards an air defence they already know, only to turn back without firing. An air defence the AI has spotted and then lost from sight still counts as a threat when it plans a sortie, until one of its units sees the spot empty or the air defence is destroyed. In flight, when an air defence covers the rest of the route, the aircraft takes a new route or turns back before it enters the air defence's range.
- Its aircraft count the missiles they fire correctly, also after the order to return; their self-defence air-to-air missiles no longer count towards their attack, and an aircraft with no guided missile left goes home. An aircraft is no longer sent on a mission without the weapon for it: an air-to-ground weapon fitted for a ground attack, an anti-radar missile for SEAD.
- Its air defence that reaches 20 km or more keeps its radar on.
- Its anti-tank gunners who are still guiding a missile are no longer moved before the impact (30 s at most). This now works for the AI ally too.
- A crew that "stays and fights" is no longer evacuated by force while its vehicle is not hit again.
- The mod's cards that the AI buys come with their turret (some used to leave without one).
- It no longer buys radar cards that players cannot buy.

### Modes and menus
- **PCM faction (armed groups)**: a third faction played by the mod's AI, groups that belong to no real organisation. **Off** (default: nothing changes), **Allied with NATO**, **Allied with Russia** or **Against everyone**. They enter from a flank, far from both bases, 3 minutes in at the earliest; they never take a zone and count for no victory. Solo only, on the official multiplayer maps (**Create a game > Multiplayer maps > Play solo**).
- **Breakthrough: Time limit**: **Per line (normal)** (default) or **No limit**. With no limit, the battle ends when line 3 is taken, when a side has had no units for 1 minute, or when the player leaves. With friends, the host chooses.
- **Squad reinforcement**: **Realistic: wounded evacuated** (default, as before) or **Base game: depots replace soldiers** (not realistic: a supply crate, a depot or an IFV refills the whole squad, the dead included). In **Create a game** (Realism tab) and in **Esc > Options > Mod**; with friends, the host's choice, shown in the lobby and in the lobby list.
- In solo, vehicles finally back up in reverse instead of turning round: a hit vehicle falling back, backing up after unloading, the reverse button, "let pass" on a narrow bridge, an artillery piece backing up after it fires. With friends, nothing changes.
- **Nuclear weapons: Disabled** also refuses the Pershing II and the Iskander-M; the description of the setting says so (6 aircraft and 2 missiles).
- A fixed weather lowers sight on the ground like the changing weather (90 / 75 / 55 %), for everyone, the AI included. It snows instead of raining on Narva and Tallinn Harbour.
- For the host, **Map size**, **Weather** and **Wrecks, bodies, fires and craters** are locked once the lobby is created; the line says "Chosen when the lobby was created: ...". They are free again once the lobby is closed.
- Nuclear weapons, Abandonment allowed and PCM faction no longer keep a locked value from the previous game.
- Enemy commander: level 1 is called **Easy** where he plays, and **Absent** only where it really turns him off; the chevrons shown are those of the right map.
- The lobby and the lobby list show the 6 ranges chosen by the host, and a Breakthrough with no time limit.
- Vanilla mode saved in your options: city fighting, electronic warfare and the view of aircraft over forests follow it from the start.
- Official skirmish: ships are placed on an enlarged map too.
- **Scenarios**: the mod no longer touches the units of the scenario's own script (the bots that the mod's commander does not play). Their helicopters are no longer put into low flight or given a fuel limit, their aircraft are no longer sent back to refuel, and their vehicles' orders are no longer moved back to the water's edge. Before, the script's helicopters could be sent home and run out of fuel, and the script no longer brought them back. In a scenario, the mod's AI commander only takes command of the infantry that leaves its own transports (or jumps from its own aircraft), never of the script's units.

### Games between friends
- The host captures supply depots like the other players.
- A friend whose loading takes long is no longer removed from the game (a black screen for several minutes).
- Only the players present vote for surrender: a friend who left no longer blocks it.
- Messages from a friend to the host that get lost on the way are sent again, a friend who comes back after a drop is no longer simulated twice, and the Logistics Front money stays right for everyone.
- With several human players, air defence no longer fires at shells, rockets and dropped bombs: it put the game out of sync. In solo, nothing changes.
- The **AI ally** and **AI ally country** lines no longer show for the host (no AI ally plays there).

### Air defence
- Networked air defence: the launcher that has taken an aircraft keeps it long enough to aim and fire (before, launchers passed the target to each other endlessly and aircraft got through).
- C-RAM and anti-aircraft guns aim right against artillery shells and mortar bombs: the mod reads the shell's real speed. In solo only (see Games between friends).
- Ships: SM-6 and ESSM missiles fire at helicopters and low-flying aircraft within the ship's radar horizon; the Mk 45 gun's anti-aircraft shell has a 10 m proximity fuse and a 120 m minimum range.
- Kinzhal and Kh-32 hypersonic missiles: only the Patriot, the S-400 and the S-350 can engage them, about one in three is shot down, and a missed shot no longer destroys the missile.
- Against helicopters in flight, the realistic spread of machine guns and cannons applies again in solo and against the AI (a check switched it off by mistake); with friends, nothing changes.
- A ground radar that is on spots a low-flying helicopter up to its radar horizon (about 20 km for a helicopter 10 m above the ground).
- 1V119 Reostat: its radar only sees ground targets that move (vehicles up to 10 km, infantry up to 5 km), once it has stood still for 5 minutes, never through a forest, and half as far in the rain.

### Aircraft and helicopters
- Your aircraft no longer leave on their own to hunt an aircraft between two orders of their queue. Automatic hunting waits for 10 s of unbroken rest and follows the **Engage helicopters / aircraft / drones** boxes (aircraft armed against air targets get them too), even against the game's automatic attack and at x4 speed.
- Aircraft no longer climb to fire at an abandoned vehicle, and no longer climb and dive in a loop over the same target.
- An aircraft that climbed to high flight to fire a missile at a ground target stays high during its attack instead of gliding back down (as over Kosovo in 1999, above 4,500 m against light air defence).
- Maverick and other fire-and-forget missiles: with Shift+click on several targets, the aircraft or helicopter sends one missile per target; a laser-guided missile stays on its target until impact.
- The guns of the F-15, F-16, F/A-18, F-22 (M61), F-35A (GAU-22), Su-24 and MiG-31 (GSh-6-23M) can fire at ground units.
- Kh-25ML: minimum range 2.5 km instead of 200 m (aircraft and helicopters).
- New real loadouts: Su-35S "1x R-37M + 2x R-77M" (not on the Chinese Su-35); Su-57 "2x R-77M + 2x R-74M2"; Mi-8AMTSh-VN and Ka-29: 8 thermobaric Ataka missiles.
- Su-57: 2 R-77 per main bay instead of 3, with prices set to match.
- Z-10W: it gets its 23 mm gun and its missiles back (the mod refused them at every loading), and its tail rotor turns.

### Anti-tank, guns and armour
- Javelin and Spike LR fired from the ground follow the game's trajectory again, which adapts to the distance: at short range they no longer fly over their target (the top attack stays).
- Autocannons: penetration set back to the manufacturers' real values (30 mm Bushmaster II 110 mm instead of 125, 57 mm, 2A42 / 2A72, GAU-8, CV9035, 20 mm, NC621...).
- Bradley ESV and Stryker ESV: new **Mine plough** button (16 km/h at most). It pushes surface-laid mines out of the way; buried and magnetic mines are not touched. The AI uses it too.
- Camouflage: a vehicle that has stood still for 4 minutes (outside a forest, without firing for 30 s) is harder to see for observers without a thermal camera; nothing changes against thermal cameras.
- Anti-drone roof: it stops a small single charge (4.5 kg at most) and tears under a heavier or tandem charge.
- ZTZ-99A and ZTQ-15: their gun-launched missiles ride a laser beam, as in real life. Chaff, jammers and towed decoys no longer fool them, but smoke can.

### Kamikaze drones
- Each kamikaze drone only has the choices of the real drone, with its charge in the name of the choice: LUCAS 18.1 kg and 194 km/h, Liutyi 75 kg, Warmate 1.4 kg (electric, 150 km/h), HX-2 4 kg (220 km/h), Switchblade 600 tandem charge (185 km/h), Mini Harpy 7 kg (electric, 370 km/h). The old choices are replaced in saved decks.

### Vehicles and cards
- Type-625 and ZBL-08AG: the base game's wheels. ZTZ-20: its turret finally turns apart from the hull.
- The base game's wheels on our vehicles no longer shine white at night.
- Fallschirmjäger (Germany): the Wirkmittel 90 is replaced by a second Panzerfaust 3.
- Ukraine and Estonia: the M252 mortar is no longer offered (it did not have its real look).

### Interface
- Cards made in South Korea and Israel show the small flag of their country (for example the K9 in Poland and Estonia, the Mini Harpy in Estonia).
- Chinese: the mod's button is called "创建对局" everywhere.
- New texts in 5 languages: PCM faction, Time limit, Squad reinforcement, snow, "No AI for this country".
- Battle log: it also notes when the AI crowds together and when it stays passive (less than 10 % of its units firing in 3 minutes).

### Performance
- Start of a battle: the aircraft choice list is read only once, under the black screen, and the mod's 3D vehicles chosen by the AI are prepared in advance.
- Fewer stutters when the AI's 3D vehicles arrive: a vehicle that the AI buys is prepared before it appears, and its images are decoded in the background.
- Less memory: the mod lets go of the 3D vehicle data that no unit on the map uses. When a battle loads, it does so once many vehicles have been read since the game started; in battle, it does so for a vehicle type that has been off the map for 8 minutes (2 minutes in Low-end PC mode). The data is read again when that vehicle comes back.
- Zombie scenario: 150 dead squads are shown at most; the oldest disappear (beyond that, the frame rate dropped).

## 6.5 (November 2026)

**Built for Broken Arrow 1.2.2.** Needs MelonLoader 0.7.3. Every player in a lobby needs 6.5: an older version shows **Wrong version**.

**Update from 6.4:** close the game, replace `Mods\BrokenArrowRealismOverhaul.dll` and copy the new `RealismOverhaul_Vehicules` folder into the game folder (let Windows replace the files). Keep MelonLoader 0.7.3 and the other folders as they are. Your decks are kept.

### Fixes
- In some scenarios the game closed a few seconds after the AI's precision strikes. Precision strikes now work exactly like in the base game.
- Javelin, JAGM, Spike LR, Hellfire Longbow and PARS 3 LR are fire-and-forget again: they are no longer lost when their shooter moves, loses sight or dies. Forest or camouflage no longer break their lock in the last metres. Smoke still stops the infrared ones (Javelin, Spike LR, PARS 3 LR); the radar-guided ones (Longbow, JAGM) see through it.
- The Arsenal armoury list no longer stays empty after a battle.
- The Test bench (F9) panel opens again.

### Vehicles
- Our vehicles' images are loaded at 2048 px at most (HD) instead of 4K or 8K: much less memory, the same clean look.
- The ZBL-08, Z-8 and Z-10W models display again.
- The PLL-05, WZ551 and ZBD-09 use the base game's wheels.
- Leopard 2A6: real mass of 62.3 t.
- Belarus: the ZSU-23-4 Shilka joins its divisions (old stock, rare).
- Poland's ZSU-23-4 Shilka is back, and Russia's Geran-2 drone returns with its own 3D model.
- Surface-to-surface missile cards are back: Bastion-P, Neptune, NSM, KN-23, Bal, DF-17.
- NATO kamikaze drones are back (LUCAS, Liutyi, Warmate, HX-2, Switchblade 600, Mini Harpy), with the look of a base-game drone until their own models are ready.

## 6.4 (November 2026)

**Built for Broken Arrow 1.2.2.** Needs MelonLoader 0.7.3. Every player in a lobby needs 6.4: an older version shows **Wrong version**.

**Update from 6.3 or 6.2:** close the game, replace `Mods\BrokenArrowRealismOverhaul.dll` and copy the new `RealismOverhaul_Vehicules` folder into the game folder (let Windows replace the files). Keep MelonLoader 0.7.3 and the other folders as they are. Your decks are kept.

### AI commander
- Spreads its supply over many depots across its half of the map, then fills them from the rear towards the front.
- Keeps air defence, radars and artillery behind the line; only shoulder-fired air defence goes forward.
- Parks its idle vehicles under cover in woods or towns, each watching a different arc, never in the open.
- Fields more infantry, with two infantry posts in the woods of each sector.
- Holds a thinner line in calm sectors and attacks weak points in force.
- Crews and pilots of destroyed vehicles walk back to base, or are picked up, and their card comes back.
- Units out of ammunition go and rearm, anti-tank and anti-air teams included.

### Buildings
- The number of places follows the building's real size: a small house no longer holds hundreds of soldiers.
- A collapse kills fewer occupants, and bursts of fire and tank shells pin a garrison down.

### Air defence and aircraft
- Against an aircraft, the best-placed launcher fires.
- Large missiles use a cold launch.
- The host sets the range of short-range air defence, MANPADS and anti-aircraft guns separately.
- Precision bombing and the AC-130's guns fire properly; the J-20 is stealthy against radar.

### Fixes
- The scenario editor shows each country only once.
- Abandoned vehicles no longer count in the zones or at the depots.
- The Chinese vehicle models are redone, with no see-through parts.

## 6.3 (November 2026)

Fixes after 6.2 and a sharper enemy commander.

## 6.2 (October 2026)

**Built for Broken Arrow 1.2.2.** Needs MelonLoader 0.7.3. Every player in a lobby needs 6.2: an older version shows **Wrong version**.

**Update from 6.1:** close the game, replace `Mods\BrokenArrowRealismOverhaul.dll` and copy the new `RealismOverhaul_Vehicules` folder into the game folder (let Windows replace the files). Keep MelonLoader 0.7.3 and the other folders. Your decks are kept.

### Fixes
- **Campaign**: the **Launch the campaign** button opens the campaign again (it lit up but did nothing). Your campaign save is never erased.
- **Arsenal**: every card is back in its country's division (some lists could be empty).
- **Nuclear aircraft cards** are put aside for now. A deck that had one still works: only that card leaves it.

### Enemy commander
- It uses its transports and its trucks, guards what it holds and attacks better.

### New
- **ZALA 421-16E2**: Russian reconnaissance drone (Russia, Recon tab).

## 6.1 (October 2026)

**Built for Broken Arrow 1.2.2.** Needs MelonLoader 0.7.3. Every player in a lobby needs 6.1: an older version shows **Wrong version**.

**Update from 6.0.3:** close the game, replace `Mods\BrokenArrowRealismOverhaul.dll` and copy the new `RealismOverhaul_Vehicules` folder into the game folder (let Windows replace the files). Keep MelonLoader 0.7.3 and the other folders. Your decks are kept. The first launch after the game update takes a few more minutes while MelonLoader rebuilds its files.

### Game 1.2.2
- The crash or freeze while a map loads, with 6.0.3 on game 1.2.2, is fixed.
- The whole mod has been checked again on the new game version.

### Battle log (diagnostics)
- New setting in **Esc > Options > Mod > Diagnostics**: **Off**, **On** or **Full**.
- It writes a log of each battle to `UserData\RealismOverhaul_Sonde` (the last 10 are kept). **On**: errors, slowdowns, memory and the battle summary (about 200 KB). **Full**: also the details of the mod's scripts and of the AI (about 3 MB).
- It records the Steam ID (or VK Play account) and nickname of every player in the battle, and the chat. Never an IP address; your Windows folder (with your user name) is hidden.
- **Nothing is sent over the Internet.** **Prepare the file to send** puts the last 5 battles into one `.zip` under 10 MB; you decide whether to send it, and you send it yourself.

### Memory and low-end PCs
- Lighter memory use: a 3D model is only read when a unit of that type appears on the map. Before, the memory could fill up at the start of a battle.
- **Low-end PC mode** (Esc > Options > Mod): **Auto** (the mod decides from your PC's memory), **Yes** or **No**.

### A new HUD
- **Mod's new HUD** (Esc > Options > Mod > Interface (HUD)): one style for all of the mod's battle display (the same colours, one background, the game's font), one badge per unit.
- **Layout mode**: drag each block of the mod with the mouse, then **Done**. Positions are kept on your PC, one set per screen shape.
- **Mod interface size**: 75 % to 150 %.
- **Mod's new HUD: No** brings back the old display, unchanged. These settings are for your PC only: nothing is sent to other players.

### Lobbies and Create a game
- **Find a lobby** rebuilt: your version and the game's, the host's rules before you join, filters (same version, friends...), and a clear **Wrong version** button for a lobby of another version.
- A new lobby screen: your side in blue, the other side in red.
- **Create a game** laid out in 7 sections. What is chosen when the lobby is created (game mode, side) stays locked while the lobby is open.

### Guide and Training centre
- Two new cards in the **Play** tab, next to Campaign, Create a game and Find a lobby:
  - **Guide**: the whole mod explained (getting started, game modes, realism modes, range settings, wounded and evacuation, engineers and repair, supply, artillery, air war and air defence, electronic warfare, the battle log, the scenario AI commander).
  - **Training centre**: learn the mod step by step.
- Both are also on the mod's home page.

### Scenarios: the AI commander follows the difficulty
- **Easy**: the scenario's script alone, no mod bots. **Normal**: the mod's enemy commander plays like a normal player. **Hard**: it plays much harder.
- **Create a game > Mod AI commander (scenario) > Off** turns it off at every difficulty. Scenario makers can also write `script_only = yes` in `baro_rules.txt`.

### Real weapons and loadouts
- **Chinese missiles** on the Chinese aircraft and helicopters, which used to fire Russian or American missiles: PL-15, PL-10, TY-90, AKD-10, HJ-10, YJ-91, YJ-83K, KD-88, YJ-12 and KD-20.
- **New bombs**: GBU-38 and GBU-32 JDAM, GBU-16 Paveway II, FAB-5000M-54, OFAB-100-120.
- **Tu-95**: one card again. Tu-95M with its FAB-5000 or FAB-9000 bombs, Tu-95MS with its Kh-55.
- **F-15EX**: up to 12 air-to-air missiles.
- **B-1B**: 24 GBU-31 in its bay.
- **Eurofighter**: IRIS-T and Meteor loadouts.

### Chat and effects
- Chat: one key press no longer types two letters, and messages arrive in the right order for every player.
- Smoke from wrecks rises straight.

### Fixes
- WZ551: its 25 mm gun is back.
- Su-30MKK: it fires its Kh-29 instead of circling the target.
- Automatic laser: it lights the target of the attack order.
- A tank sent to a lake shore no longer drives into deep water.

### New vehicles
- They arrive step by step, each one after its check in game.

## 6.0.3 (October 2026)
China with its own vehicle models and real weapons on them; towing with every vehicle; a clean icon for every button; number of players chosen by the host (co-op up to 5, PvP up to 5 v 5); unit cap per player or Dynamic; one enemy commander for every two players; official missions in co-op; host settings for air defence, missile and artillery ranges, aircraft spawn and abandonment; C-RAM against shells, rockets and mortar bombs; real lines of sight over forests; capture by balance of forces; UMPK, SDB, StormBreaker, HARM and JSOW loadouts; a more active AI ally; fixes from player reports.

## 6.0.2 (October 2026)
China playable with new infantry; force fire on buildings with HE; Breakthrough at a real 3 to 1; an AI commander with a player's economy; real ranges of glide bombs and air-to-air missiles; recovery vehicles back; royalty-free music only.

## 6.0.1 (October 2026)
Final game 1.2.1; cards replaced in saved decks instead of removed; abandoned vehicles can be destroyed; Automatic / Manual laser.

## 6.0 (October 2026)
Built for game 1.2.1 (Unity 6); a Vanilla realism mode and a Dynamic unit cap; ranges and speeds checked against real figures; sub-mods through the BARO Workshop.

Older versions: see the Release history in [README.md](README.md).
