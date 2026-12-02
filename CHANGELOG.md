# Changelog

All notable changes to Broken Arrow Realism Overhaul. Texts and translations are made with AI tools.

## 6.9 (December 2026)

**Built for Broken Arrow 1.3.0.** The game's 1.3.0 update broke 6.8: on game 1.3.0, use 6.9. Needs MelonLoader 0.7.3. Every player in a lobby needs 6.9: an older version shows **Wrong version**.

**Update from 6.8:** close the game, replace `Mods\BrokenArrowRealismOverhaul.dll`, then copy the `RealismOverhaul_Vehicules` folder and the **new** `RealismOverhaul_Sons` folder (the mod's sounds) into the game folder (let Windows replace the files). Keep MelonLoader 0.7.3 and the other folders as they are. Your decks are kept; a card that was removed disappears from them.

### Game 1.3.0
- 6.9 is rebuilt for the game's 1.3.0 update. 6.8 no longer works on game 1.3.0.
- The game's own intro is skipped; the mod's intro is shown.

### Games and host rules
- New **Capture zones** mode, with a **Game length** of 30, 45, 60 (default) or 90 minutes.
- New host rule **Infantry only**: only infantry and unarmed transports and supply vehicles can be deployed.
- Delay before helicopters and before aircraft can be chosen (from the start, or 2 to 30 minutes).
- **Supply price per tonne** (x0.5 to x2) and **Income per tonne** for players and for bots (x1 to x3), chosen by the host before the game.
- **Allied AI deck**: Automatic, or one of your saved decks for the allied AI of each side.
- **Guns and direct fire**: a new range line for tank guns and autocannons. The host chooses Realistic (default), 50 %, 25 % or Base game.
- **Nuclear weapons** now have 3 choices: **Limited (2 per side)** (new default), no limit, or disabled. The nuclear Pershing II and Iskander-M cards are removed.

### Logistics Front and Command post hunt
- The base is a strip at the rear of each side, 2.5 km deep, with 3 ground exits. Each exit is guarded by a free anti-tank team, put back 2 minutes after it is lost.
- Each player and each AI commander gets 4 free command vehicles: HQ, HQ 2, aviation and helicopters, outside the unit cap. Without the aviation vehicle you can no longer call aircraft; without the helicopter vehicle, no more helicopters; with both HQs lost, your income is halved.
- An enemy inside your base lowers its income (x0.75 when contested by vehicles, x0.5 when occupied by infantry).
- A base or an exit held for 3 minutes is searched: what is inside can be seen by both sides.
- Command post hunt: a side loses when every main HQ of all its players is destroyed.

### Entrenchment and engineers
- 5 entrenchment levels (Hasty cover, Fighting hole, Dug in, Overhead cover, Strongpoint), shown on your squads with the progress to the next level.
- Protection depends on the weapon (bullets, heavy machine guns, grenades, autocannons, tank shells, rockets, mortars, light and heavy artillery) and on the ground (forest, forest edge, ruins, open field).
- A hole stays when its squad leaves it, for the next squad of the same side.
- Close combat against a position (**Assaulting positions** setting); in forests, artillery, mortar and rocket rounds burst in the trees.
- Engineers lay **anti-tank obstacles** (hedgehogs and dragon's teeth) that vehicles cannot cross until a breach is made.
- One engineer card does everything (mines, repairs, building) instead of separate sapper cards.
- **Clear building**: preparatory fire by the supporting units, then the assault squads rush in; one building after another in a 75 m zone.
- **Prepared points**: the artillery registers on 3 points of your choice and fires more accurately on them after 3 minutes.

### Combat
- Explosion blast: troops close to a heavy explosion are knocked down, stunned or left with ringing ears (time shown when you select your unit).
- Infantry that stays still for 30 s in a forest, in vegetation or in a hole (level 2 or more) without firing hides; it is found by infantry walking past or by a vehicle driving close.
- Night vision follows each unit's real equipment (thermal sights, night vision goggles or none); illumination shells light up the ground under the flare for both sides.
- Infantry thermobaric weapons (RShG-1, RShG-2, RPO-A, RPO-M, TBG-7V, TBG-7L, Bur) use their real explosive weight; they no longer wipe out a squad or an IFV in one shot.
- A tank's high-explosive shell no longer kills a heavy tank from the rear in one shot.

### Explosions and sounds
- Shell dust, shock wave, bombardment haze and real-size craters, depending on the game's visual effects quality; they step down on their own if the frame rate drops.
- New sounds for small arms, machine guns, autocannons, tank guns, artillery and explosions, echoes depending on the surroundings, and distant gunfire.
- The player's Chinese and French units speak their own language (volunteer voices, credited in `RealismOverhaul_Sons`).

### Interface
- New settings in the Mod tab: **Icon scale**, **Minimap size**, **Unit names**, **Range circles (Alt)**, **Alert reminders**, **Staff report**, **Friendly front line**, **Show reinforcements en route**, **Show cover under the cursor**, **Board transports** key, **Enemy supply markers**.
- **March in column** button for vehicles.
- Graphics drop-down menus are readable again.

### Supply
- Aircraft and drones no longer see depots, crates and supply trucks; ground units and helicopters still do.
- **Enemy supply markers** show the last known position of enemy supply.

### Civilians
- New **Civilians** setting (off by default): civilians live in the towns.

### Nuclear and radiation
- After a nuclear strike, a radioactive zone stays: infantry and crews receive a dose, with a Geiger counter sound; never in the campaign or in missions.
- CBRN units for 8 countries survey the zone, measure the radiation and show its levels to their side.
- Radiation no longer removes zones from a scenario.

### Countries and decks
- **Israel** is playable, on the NATO side: Merkava IV, Namer, D9R, M113, AH-64D, Israeli F-35 and F-16, and its own infantry (Golani, Sayeret...).
- Poland reworked: F-35A in service, Spike LR anti-tank team, new default deck.
- Belarus gets the Mi-8MTV-5.
- North Korea is removed from the mod.
- 8 cards per category instead of 7 (logistics stays at 7).
- More infantry in the decks (up to 15 per card, more for some small armies).
- The armed groups (PCM, not playable) can be viewed in the Arsenal; the Arsenal and the deck builder are tidier.

### Vehicles
- More playable vehicles for everyone: PT-91A Twardy, DANA, old Rosomak (3rd look of the KTO Rosomak), Strv 103B, Rafale C, Z-9W, J-11, J-15, J-35, H-6, Leopard 2A4, 2A6 and 2A7V, RAM-II, Supercam and CBRN vehicles. The F/A-18F joins the US deck.
- Real weapons and real stats for many NATO, Chinese and Russian vehicles.
- German F-35A: 1 bomb and 1 AIM-120 per bay.
- Su-25SM: its Kh-38ML missiles are back on game 1.3.0.
- CBRN vehicles: turrets fixed.
- Real weapons opened to everyone: Tigre HAD with Hellfire, Kh-35U and Kh-31A on Russian aircraft, LS-6, PL-17, Long Neptune, real rates of fire for several anti-aircraft guns.
- BTR-70 rear and roof armour fixed; real speeds for the Leclerc, Leopard 2A6, Mi-35M and J-6.
- The MiG-31K (no air-to-air radar) no longer sees aircraft 100 km away; drones see aircraft better.

### Missiles
- Only one guided missile at a time on the same target, even between different aircraft or helicopters (Maverick included).
- A notice tells you when your radar exists but is not ready.

### AI commander
- More offensive on the Logistics Front: counter-attacks and pursuits; a late vehicle waits for a second one instead of attacking alone.
- It holds a continuous line and fills the gaps, places each unit according to its role (mortars, anti-tank, layered air defence) and knows how to dislodge an entrenched position and clear a building.
- With 3 players against 1 AI, the AI plays one slot per player.

### Fixes
- The test range's infinite ammunition, fuel and money no longer reach normal games.
- Errors at launch fixed (80318 and others).
- Zombie scenarios: original map size, the game's own fires and Halloween night.
- French sappers can now lay mines.
## 6.8 (November 2026)

**Built for Broken Arrow 1.2.2.1.** Needs MelonLoader 0.7.3. Every player in a lobby needs 6.8: an older version shows **Wrong version**.

**Update from 6.7:** close the game, replace `Mods\BrokenArrowRealismOverhaul.dll` and copy the `RealismOverhaul_Vehicules` folder into the game folder, as before (let Windows replace the files). Keep MelonLoader 0.7.3 and the other folders as they are. Your decks are kept; a card that was removed disappears from them.

### Missiles and aircraft
- Hellfire, JAGM, AKD-10, LMUR and PARS 3 LR fly the game's own arc again. They no longer lose their target just after launch: no more strings of misses and no more salvos on the same target.
- Spike LR, PARS 3 LR, Javelin and JAGM keep their target, and only one guided missile flies at a target at a time.
- FPV drones fire again: they no longer climb out of the range of their own charge.
- Aircraft no longer climb on their own to fire a short-range air-to-ground missile (22 km or less: Vikhr, Kh-25, Maverick, Hellfire...). An aircraft ordered to fly low stays low, also to fire.
- The A-10 slows down to 598 km/h for its gun runs.
- Your aircraft with no order or on patrol no longer leave on their own to hunt.
- AIM-9X, R-73, IRIS-T and MICA can fire at cruise missiles (never at anything faster than Mach 3).

### Air defence and radars
- C-RAM and PLB-625 move on to the next shell after a miss.
- The 92N6E, 96L6E, HT-233, HQ-16, Type 120 and Type 305B have the radar button: switched on, they count as a radar that is on, and they emit.
- The 2K12 Kub fires its real 3M9 missile (24 km). The HQ-17 fires its 8 missiles from 8 different cells.

### AI commander
- At the start of a battle it buys medium tanks and IFVs first; the T-14, T-15 and ZTZ-99A come later.
- During its attacks it spends its money and always keeps 3,000 points. Its attack group is refilled from its reserve, and its counter-attacks are bigger (up to 4 more units). At its unit cap, it uses its reserve instead of buying.
- It takes reinforcements within 5 km first and only buys a unit that can arrive in time. Its engineer truck waits for its sappers.
- A vehicle whose squad is dead goes back into service; an abandoned vehicle no longer gets a mission.
- No more stutter when it sends one of the mod's vehicles into battle (the vehicle arrives a few seconds later).
- Its T-90M has its turret again, and the MELLS sights are back.

### Vision and shells
- A vehicle at the edge of a forest can be seen; only a vehicle really under the trees stays hidden.
- Tanks pick the right shell: an M1A1 HC fires APFSDS, not HEAT, at the front of a T-72.

### Campaign
- In missions, the mod leaves the script's units, cameras and dialogues alone.
- US_M04 Kaliningrad: the Delta Force squads are no longer killed during the cutscene, and the night mission no longer gets stuck when the target is killed during the scene.
- US_M04 Kaliningrad: the HIMARS PrSM missiles fly the game's ballistic path (about 15 s instead of more than a minute), so they reach their target before it moves away.
- RU_C01 Ignalina: the script's units appear in their own place, and the allied Mi-8s unload everyone and leave.
- RU_C02 Self-service: the Mi-26s reach the containers.
- US_M02 Blockade: the truck column drives to the end; a vehicle of the mod's AI parked on the road moves aside (never yours).
- In missions, helicopters in high flight fly at 40 m, as in the base game (300 m in skirmish, as before).

### Lobbies and settings
- **Join a lobby** now lists the mod's players online under the lobbies: in game, in a lobby or in the menu. The **Change** button picks who sees you: **Everyone**, **My Steam friends** or **Nobody**.
- New setting in **Esc > Options > Mod**: **Icon size**, **Small (default)**, **Medium**, **Base game** or **Large**.
- The **Camera** line is back in the Mod tab: **Free** (default) or **Game's own**.

### Games between friends
- Loadout choices are the same in every language. Before, some of the mod's aircraft and helicopters lost choices in French, Russian, German or Chinese, which could put a game out of sync.
- The elite speeds of the national copies work in every language.

### Infantry
- New national infantry cards: Ukraine (SSO, HUR), Poland, France (Foreign Legion, 2e REP, COS), Belarus, Kazakhstan, China, North Korea, Lithuania and Germany (Kampfschwimmer, Gebirgsjäger), plus the United Kingdom, Italy, the Netherlands, Spain, Sweden and Norway in the Europe deck. Elite groups.
- Russian SSO squads carry RPG-26.
- German teams use the base game's squads (nothing from a DLC), with the G28. The British mortar team has its real name, "L16A2 mortar detachment". No more MILAN in the Polish deck.

### Vehicles
- EBRC Jaguar shows its own model, with a 40 mm gun that elevates. The Challenger 2 and BTR-4E guns elevate with the aim. FV432 Bulldog: cupola on the right.
- KTO Rosomak shows its model again, with a base-game turret. Leclerc, CAESAR, VBCI and Bayraktar TB2 show their models again.
- Missiles hang under their pylons: J-10C, MiG-23ML, J-6, J-15, Z-10W; the H-6K carries its 6 KD-20.
- Shots leave from the right place: Marder, Gepard, WZ551, PLZ-05, AMX-10RC, BJ212, BMPT-72, PLB-625, Namer, Merkava IV, Puma, PTL-02, BTR-4E, Mengshi CSK-181.
- No more weapons or parts of another country left visible on the VBL, PVP, Lince, VAB, Fuchs, Boxer, Griffon, Dingo, Kozak-5, Varta, BPM-97, VM90P, Rosomak, Dongfeng, Novator and M3. Cobra and KamAZ: the Kord sits on the roof.
- Holes closed on many models: you no longer see through them.
- Marder 1A3 and Challenger 2 have their smoke launchers.
- Some unarmoured cars carry a small supply reserve (200 kg, 100 m, when stopped).

### Weapons and ammunition
- ZTL-11: real 105 mm gun. PGZ-04A: real FN-6 missile. Z-10 and Z-10W: Chinese 70 mm rockets. PLZ-05, ZTZ-99A and ZTQ-15: Chinese QJC-88 machine gun; the WZT-3 loses its Kord.
- Leopard 2A6 and 2A8: the loader's MG3 fires.
- Real ranges: PL-12 70 km, Meteor 200 km, MMP 4 km, helicopter Mistral 6.5 km.
- Real shell names for the Leclerc and the Merkava IV.
- J-6: 2 PL-2 and 3 NR-30 guns. Su-30MKK: Kh-31P and KAB-500. J-10C: LT-2. H-6K: KD-20 with no DLC part.
- 82-BM-37 and L16 mortars at their real range; 2S22 Bohdana: 5 rounds per minute.
- Real ammunition counts: Marder 1A3 5 MILAN, BMD-2 2,000 PKT rounds, Scimitar 3,000, M10 Booker 42 shells, MT-LB Strela 8 missiles, Tu-142 8 Kh-35U, Grad 32 HE + 8 9M28K, M109A6 and M109A7 39, Msta-S 50, Akatsia 46, B-1B 30 CBU-105, B-52H 12 GBU-31, RAH-66 one Hellfire per rail.
- No more DLC parts on the Su-34, Su-24M2 and B-52H.
- AMX-30D: a single machine gun. ZBD-04A: no hull machine guns. Typhoon-K: 16 seats.
- The Mirage 2000-5F and the Typhoon no longer carry a US jamming pod by default. The Hrim-2 no longer offers the Iskander turret.
- Loadouts with no source removed: AH-1Z DAGR, J-10C KD-88, H-6A 6x FAB-1500, Tu-95 2x FAB-5000.

### Cards
- 14 more playable vehicles (16 cards): F-14D Super Tomcat, D9R, Gerbera, Black Hornet, S-60 (two cards), Strv 81, Fennek (Germany and the Netherlands), Jackal 2, Leopard 1A5, T-64BV (two cards), GBC 180, Type 99 and the 1S91 radar, each with its own model.
- Merkava IV and Namer removed from the US and Russian sides.
- Removed: Bal, KamAZ Lancet, German GMW team, T-62MV, T-72B3 obr. 2022, Peugeot P4.
- The S-125 uses the S-300PM launcher again.
- Proper descriptions for the mod's cards (Leclerc, CSK-181, Hilux, ZU-23-2...). The Hilux and the L200 show the Japanese flag.

### Arsenal
- With one country selected, the Arsenal shows that country's heading and flag.

### Stability
- In battle, the mod restarts the game's memory clean-up if it stops (after a very long battle the game could fill the memory and close).

## 6.7 (November 2026)

**Built for Broken Arrow 1.2.2.1.** Needs MelonLoader 0.7.3. Every player in a lobby needs 6.7: an older version shows **Wrong version**.

**Update from 6.6:** close the game, replace `Mods\BrokenArrowRealismOverhaul.dll` and copy the `RealismOverhaul_Vehicules` folder into the game folder, as before (let Windows replace the files). Keep MelonLoader 0.7.3 and the other folders as they are. Your decks are kept.

- Vision: the 6.6 bug is fixed and the real sight ranges are back (real tank sights, aircraft targeting pods at 10 km, Global Hawk at 15 km). Forests still block the view.
- Mod vehicles checked one by one: real weapons and ammunition from the right country (for example Puma with Spike LR, Jaguar with MMP, VBL and Lince with the 12.7 mm M2), real aircraft loadouts on their real pylons, wheels and remote weapon stations from the original game, a single card for each Leopard 2.
- Radars: one switched-on radar on your side (allies included) links all your long-range air defence; without a radar, it only fires at close range. A radar that is emitting can be hunted by anti-radiation missiles. Radars are in the Logistics tab.
- PLB-625: real model, 25 mm rotary cannon and 4 FN-16 missiles; it intercepts shells, rockets and missiles like the C-RAM.
- Fastest route: units take the route that is quickest in time; the highway passage on Suwalki Gap is open again. Setting: **Vehicle routes**.
- AI commander: it attacks instead of staying in its base, its artillery fires, no more infantry forgotten at the back, it holds villages, keeps a fallback line and support in the rear, and spends its money (a 3,000-point reserve, like a player). Supply depots in order: small ones at the front, large ones in the rear.
- Weather: Night and Sun no longer bring rain; it only rains if you choose Rain.
- Scenario editor: choose the enemy side (CSTO or NATO) and offer a choice of decks (baro_rules: enemy_side, enemy_decks, player_decks).
- Arsenal: no more empty headings when you filter by country. HX-2: no more duplicate choices in the editor.
- New vehicles and fixes: 2K12 Kub, Mirage 2000-5F, ZU-23-2 at the right size, Mengshi, Hilux; UAZ Patriot with 6 passengers, text the right way round again; HQ-7A removed.
- Memory better handled in long games, and a faster return to the menu.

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
