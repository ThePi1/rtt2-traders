# Quest tracker

The design and build status of every rtt2-traders quest. This file replaced the "Quest Sheet _ Quest Items" spreadsheet on 2026-11-19; edit quests here, not in the sheet.

**Status**
- **Built:** in the repo, not yet audited (quests built after the 2026-11-19 audit start here).
- **Audited:** in the repo and checked against the design. Fixes are in Notes.
- **Needs check:** built, but something can only be confirmed in game. See [Check in game](#check-in-game).
- **To build:** not in the repo yet.
- **Flagged:** needs a decision or information from you. See [Flags for you](#flags-for-you).
- **Skipped:** can't be built as designed. The reason is in Notes.

Quest ids are the quest's `_id` in `db/CustomQuests/<trader>/Quests`. Unlocked-by and Reward are the original design notes; the built quest may differ, and Notes says how.

## Flags for you

### Text to fix

Nothing open.

### Open design questions

- [ ] **To do – Q28 Refusal and Q29 Acceptance:** make the Demon Stim and Angel Stim items, then add them as these quests' rewards. Also listed under [Custom quest items](#custom-quest-items).
- [ ] **To do – custom models for A29 and A30:** the Misato Bodypillow (`e8990a57a89c3744b68fd377`, A29) is a Cat figurine clone and the Lance of Longinus (`7ed1a943815a71a6cbec2de3`, A30) is a Pointy guy figurine clone. Make their models and bundles, then point each item at its bundle in `db/CustomItems/misato_bodypillow.json` and `lance_of_longinus.json`.

From the new quests (built 2026-11-19). Every new quest's description and success text is my [PH] text.

- [ ] **Not built, waiting on you** (reasons in each row's Notes):
  - Skipped on purpose: L31 (repeats L32).
- [ ] **Design rewards left out:**
  - V12: Pyramid Head Funko. Skipped for now: needs a new model.
  - Left out on purpose: A10's Price unlock (Q8 already unlocks Price) and X22's Chimera unlock.
- [ ] **Placeholders and readings to confirm:**
  - S1 and S16: "rogues" on Labs built as Raiders.
  - A7: check the design, since it may need a Xiaoming tie-in.


## Check in game

Zone positions are the box centre in game coordinates (x, y, z). Sizes are width × height × depth in metres.

### Zones to check in game

All Customs, Factory and Woods zones were verified in game on 2026-11-22.
All Shoreline and Interchange zones were verified in game on 2026-11-22.

- [x] **`Q20_2` – Offering to the Eye, Shoreline church.** Moved from Woods (2026-11-21). Centre (255.5, -52.4, -106.5), 18 × 5 × 12, over the church main hall; floor at -53.9 m. Check that walking into the hall completes the step. Verified in game 2026-11-22.
From the audit (existing zones):

- [ ] **`L94_1`, `L94_2`, `L94_3` – Faster Dayo 2, Reserve.** Now wired to the steps in order: red guard tower top floor, Black Knight rooftop post, White Bishop rooftop mortar. Check each zone is at the spot its step names. They sit at (118.4, 0.6, -86.2), (11.8, 0.1, -15.7) and (-74.0, 0.7, -29.7).
- [ ] **`L92` – Gun Nut 3, Reserve.** Now wired to the repair kit placement; at (103.3, -5.9, 49.9) by the repair base. Check it's in the RB-ST room.
- [x] **`Q21` – An Eye Cannot Speak, Shoreline resort.** The box spans 1.5–2.5 m high, and the nearest floor the game maps is at -3.7 m. Fine if it's on an upper floor bots never walk; otherwise you can't reach it. Verified in game 2026-11-22.
- [ ] **`z_q10_gzbench` – Load-Bearing Citizen 1, Ground Zero.** The box spans 30.4–31.4 m, and the nearest mapped floor is 23.4 m. Same as `Q21`.
- [x] **`F11_2` – Sacramentum, Shoreline.** Renamed from `F5_2`, its only change. Check the rooster can still be placed. Verified in game 2026-11-22.

New zones are in the map files in `db/CustomQuestZones` (`woods.json`, `ground_zero.json` and so on). The first four are the least certain.

- [x] **`C7_1` – Loot Lord 2, Woods depot Biotoilets.** Centre (-706, 9.35, 98), 4 × 3 × 5. The game has no floor data here, so the height was guessed from the objects. Check that standing inside the toilets completes the step. Verified in game 2026-11-22.
- [x] **`C7_2` – Loot Lord 2, Woods Train Depot old house (bunk area).** Moved in game (2026-11-22): centre (-655.91, 8.60, 178.07), 5.8 × 2.5 × 9.1, turned 3.6°. Verified in game 2026-11-22.
- [ ] **`C8` – Loot Lord 3, Lighthouse.** Centre (129, 10.922, -584.5), 9 × 4 × 12. Placed on the rocks past the minefield east of the Water Treatment Plant. Check that the spot matches the quest text and can see the machine guns.
- [x] **`C4_2` – Back To The Future, Customs dorm 206.** Centre (229.6, 3.91, 138.4), 2 × 2.5 × 2.4, turned 3.5°. This is a place-item zone in the hallway outside room 206 in the two-story dorm. It overlaps the game's own zone `huntsman_020`, so check that the place-item prompt still appears. Verified in game 2026-11-22.
- [ ] **`C9` – The Gungeon, Reserve.** Shrunk to the gunsmithing workshop in the Black Bishop basement (2026-11-21): centre (-155.54, -8.067, -14.01), 16.5 × 2.9 × 8, turned 15.5°. It holds the repair-station workbenches, vises and toolboxes; the floor is at -9.45 m. Check that walking into the workshop completes the step and the corridor outside doesn't.
- [x] **`C6` – Loot Lord 1, Shoreline.** Centre (-628.01, -18.436, -236.04), 13.3 × 8.6 × 30, turned 17°. Placed in the Agrocomplex hangar with the toolboxes and welding machine (the sheet's "tool warehouse"). The other candidate is the pier warehouse. Verified in game 2026-11-22.
- [ ] **`C1_1` – Deja-Vu, Ground Zero.** Centre (-13, 31.471, 76), 16 × 4 × 30. Open-plan office on the TerraGroup building's second floor. Check it on both Ground Zero versions.
- [ ] **`C1_2` – Deja-Vu, Ground Zero.** Centre (81.5, 15.734, 100.5), 8 × 4 × 17. Underground meat truck and the lane beside it. Check it on both versions.
- [x] **`C7_3` – Loot Lord 2, Woods cultist bunker.** Centre (-273, 8.94, -413), 17 × 3.5 × 15. Verified in game 2026-11-22.
- [x] **`C4` – Back To The Future, director's door.** Not a new zone: the step now uses the existing `C4` outside the Tarcone director's office, instead of the missing `C4_1`. Verified in game 2026-11-22.
- [ ] **`C10` – Loot Lord 4, Labyrinth.** Not a new zone: the step pointed at `C9` and now uses the existing `C10`.

### Quest fixes to check in game

- [ ] **Q25 Daedalus' Curse:** Priest should now always carry the Labrys keycard. `priestLoot()` makes it his only special-loot item and always rolls 1 special item, which is placed before his other loot. Kill a few Priests and check each drops one.
#### Committed in `3bcf9ab`

- [ ] **Hooligan Hunt 1:** kills count on Customs only.
- [ ] **Healthy nor Wealthy nor Wise 3:** counts on both Ground Zero versions.
- [ ] **Auto Price 3:** counts on Reserve only.
- [ ] **Auto Price 1:** counts on Woods only. This map limit is new.
- [ ] **DevOps 3:** counts on Streets only. This map limit is new.
- [ ] **Healthy nor Wealthy nor Wise 1:** has 9 room steps now. Step 10 (room 223) was dropped because that room doesn't exist.
- [ ] **Q14 The Laboratory:** gives a TerraGroup Labs keycard on completion.
- [ ] **Q15 Big Brained:** the Signal Booster offer at Chimera unlocks only after this quest.
- [ ] **Q18 My Cherry:** gives 4 Electronic components.

#### Committed in `aafd085`

- [ ] **Q22 The Eye Looks Back and Q23 The Case:** each one only unlocks once the previous quest is turned in.
- [x] **Q23 The Case:** the statues can be placed at the Woods cultist circle (zone `F11`). Verified in game 2026-11-22.
- [ ] **Q24 My Prayers Are Answered:** Secure Folder 0052 spawns at the Woods cultist circle, at (196.0, 0.6, -7.2). It's the custom copy, so base-game quests don't take it.
- [ ] **Q25 Daedalus' Curse:**
  - The quest gives 1 Labrys keycard.
  - Voron's Labrys keycard offer (121,000 RUB, LL1) unlocks.
- [ ] **Q26 Into The Maze:** gives both Bitcoins.
- [ ] **Q27 Purgatory:** only unlocks after Q26 is turned in.
- [ ] **Q28 Refusal and Q29 Acceptance:** turning one in fails the other.
- [ ] **Q30 Thank You For Playing:** gives 1,000 XP and 1 Bitcoin.

### New quests to check in game (built 2026-11-19)

New zones are in `db/CustomQuestZones`, one file per map (`customs.json`, `streets.json` and so on). Every row marked **Needs check** names its zones. These are the least certain:

- [ ] **Heights I set by hand**, because the game's floor map only had another storey there:
  - `A24_3` (Concordia apartment 8 armchair)
  - `P4_1` (Tarbank)
  - `P9_2` (IDEA cafe) – verified 2026-11-22
  - `X15` (Klimov food court)
  - `X24_1` (W222), `X24_2` (E306), `X24_4` (east wing room 110, the blue-tape office) – verified 2026-11-22
  - `X3_4` (gas station) – verified 2026-11-22
  - `N16` (island) – verified 2026-11-22
  - `N17` (cinema stage)
  - `S10_1` (sky-bridge)
- [ ] **No floor mapped at all; check that they're reachable:**
  - `A20_1` and `A20_2` (crashed drones) – verified 2026-11-22
  - `X2_2` (train) – verified 2026-11-22
  - `X19` (Transtechexport)
  - `X20_4` (Sadovaya Burger Spot)
  - `P13_2` (Sportmarket)
  - `P6` (street ATM)
  - `P17` (Brodion bar)
  - `V20` (covered boat in the pier storage) – verified 2026-11-22
- [ ] **New forced spawns:**
  - A8 Hidden Shipment at the Shoreline railway bridge
  - A28 Case For Atlas in the resort helicopter
  - X19 Wrapped Package in Transtechexport
  - N15 Rap Journal in the Interchange book store
  - V20 Final Sacrifice on Ground Zero (existing spot, new item)
- [ ] **Overlapping place zones:** the game remembers only the last one you walked into.
  - `P18` and `V2` sit together in dorm 314, inside Jaeger's `huntsman_020`.
  - `P10_2` (now a positive scale; it was -29 × -9 × -14) overlaps Ragman's `place_merch_020_1`.
  - `P9_3` was moved to the metal table in the Customs garages to stay clear of `huntsman_020`.
- [ ] **Conditions no base quest uses:**
  - N1 and N2 (UseItem counters)
  - L44 (10 minutes dehydrated and exhausted)
  - X9 (headshot kills while wearing Killa's helmet, on raids you survive)
  - L116 and L109 (excluded armor and optics lists)
- [ ] **Plants:** each plant takes one whole item or stack and counts 1. A20 now asks for one stack of dollars per drone, P4 for one stack per building, V2 for 2 separate GPUs.


### New quests to check in game (built 2026-11-21)

- [ ] **X6 Delay, Deny, Defend:** the new Faulty Gunpowder spawns on the desk next to the safe in the Tarcone director's office (Customs, `bigmap_forced.json`). Plant zone `X6` is the X-ray control room on the 2nd floor of the Zmeisky 4a polyclinic (Streets), next to the fluorograph. Check the item spawns, can be carried to Streets, and the plant prompt shows in the control room.
- [ ] **P16 Courtesy Call - Part 4:** the new Bowling Ball spawns at (-271.5, -0.5, -98.0), the middle of the 2nd-floor lounge in the resort's east wing (`shoreline_forced.json`). It drops onto the floor (about -0.84); check it lands in the room and can be picked up.
- [ ] **A30 All Comes Tumbling Down:** the Lance of Longinus spawns at (-251.8, 4.4, -325.0), the middle of the security arsenal (R23, red keycard) on the Lab's upper level (floor 4.10). It drops onto the floor; check it lands in the room and can be picked up.
- [ ] **A29 God's Child, Herself:** the Misato Bodypillow spawns at (-211.76, 3.5, 297.29), the middle of the hookah lounge's main room on Malevicha 5 (inside the game's `Hookah_quest` zone, floor 3.22). It drops onto the floor; check it lands in the room and can be picked up.
- [ ] **X21 Gotcha, Gatcha:** zones `X21_1` (open-plan office) and `X21_2` (kitchen) in the Zmeisky 6 game studio, and `X21_3` in the lobby of the hookah lounge on Malevicha 5 (the relaxation room), between the base game's `Hookah_quest` zone and the street entrance. Check `X21_3` covers the lobby floor.
- [ ] **A3 500 Cigarettes:** zone `A3` moved from the Cardinal sauna to the safe by the hookah lounge (ground floor of Malevicha 5, at -204.6, 289.6). Check it is the right safe and the zone reaches it.
- [ ] **L42 Safe on Block 1:** six marker zones `L42_1`–`L42_6`, one on each red MSI Aegis PC in the Zmeisky 6 office (`L42_6` is in the director's office). Check each marker prompt appears at its PC.
- [ ] **V13 Pickup 1:** new Sacrifice case spawn in the candle circle of the ground-floor cultist flat on Chekannaya 13 (Streets, at 188.7, 0.1, 226.3).
- [ ] **V14 Pickup 2:** new Sacrifice case spawn at the cult circle in the Woods sunken village (-88.7, 12.8, -717.6), my reading of "sunken circle". Check it lands on the ground.

## Story acts

The story (Q) is split into four acts. Each act ends in a finale arc, and the finale's first quest needs milestones from every trader line open by then. Optional side branches can stay dead ends.

| Act | Finale arc | The finale's first quest also needs |
| --- | --- | --- |
| I: Back in Tarkov | Q14 The Laboratory → Q16 Routed | F4, P5, A5, X6, N3 |
| II: The Network | Q17 My Paradise → Q20 Offering to the Eye | A14, F8, P12, X12, N9, S10 |
| III: The Eye | Q22 The Eye Looks Back → Q25 Daedalus' Curse | F12, P16, A23, X19, N13, L21 (and Q25 needs V12) |
| IV: The Maze | Q26 Into The Maze → Q30 Thanks For Playing | F14, P20, A30, X25, V20, S21, N17, C10 |

**Parallel strands.** The long chains split into two strands that rejoin:
- **Atlas:** after A14, A15–A18 → A21–A23 runs alongside A19–A20 → A24–A27. Both rejoin at A28.
- **Price:** after P8, P9–P12 runs alongside P13–P16. Both rejoin at P17.
- **Voron:** after V6, V7–V12 runs alongside V13–V16. Both rejoin at V17.
- **Xiaoming:** after X10, X11–X15 runs alongside X16–X19. Both rejoin at X20. After X20, X21–X22 runs alongside X23–X24. Both rejoin at X25.

**Cross-links.** F11 needs Q20 (the same cult sites), Q25 needs V12 (both hunt the Priest), N13 needs X3 (the injector cases), X7 needs N6, F13 needs P6, A14 needs Q14 and C14 needs Q16.

**Domain Expansion in waves.** L33–L57 open with L32 as before. L60–L84 also need Q20, and L87–L117 also need Q25. L120 Ace's Legacy needs Q30, so it's post-game.

## Trader loyalty

Every RTT2 trader uses the same loyalty levels:

| LL | Level | Standing | Sales (RUB traders) | Atlas (USD) | Weiss (EUR) |
| --- | --- | --- | --- | --- | --- |
| 2 | 15 | 1.0 | 150,000 | 1,250 | 1,100 |
| 3 | 25 | 2.0 | 500,000 | 4,150 | 3,750 |
| 4 | 35 | 3.0 | 1,000,000 | 8,250 | 7,500 |

Atlas trades in dollars and Weiss in euros. Xiaoming sells both currencies at LL1, at 136 ₽ per dollar and 158 ₽ per euro.

**Standing from quests.** Only a trader's own quests give that trader standing. The exception is Chimera, whose story standing comes from the act finales. "Story" quests are those Q30 needs through the act gates. Each trader's story quests add up to about 4.0, so a player reaches LL4 with about 70–88% of them done. Side quests add a buffer on top.

| Trader | Per story quest | Per side quest | Story total | With side quests |
| --- | --- | --- | --- | --- |
| Chimera | Q4–Q15 (except Q9) +0.05; Q16 +0.5; Q20 +1.0; Q25 +1.0; Q26 +0.5; C10 +0.25 | Q9 and the other C quests +0.05 | 3.80 | 4.80 |
| Xiaoming | +0.16 | — | 4.00 | 4.00 |
| Atlas | +0.14 | — | 4.20 | 4.20 |
| Price | +0.20 | — | 4.00 | 4.00 |
| Needle | +0.27 | N1, N2 +0.15 | 4.05 | 4.35 |
| Weiss | +0.33 | S2–S4, S7, S8, S14–S17 +0.10 | 3.96 | 4.86 |
| Voron | +0.20 | — | 4.00 | 4.00 |

**When each LL arrives** (story quests only; the level requirement can hold it back further):

| Trader | LL2 | LL3 | LL4 |
| --- | --- | --- | --- |
| Chimera | Q16 (end of Act I) | Q20 (end of Act II) | Q25 (end of Act III) |
| Price | P5 (Act I) | P10 (Act II) | P15 (Act III) |
| Xiaoming | X7 (Act II) | X16 (Act III) | X15 (Act IV) |
| Atlas | A8 (Act II) | A15 (Act III) | A19 (Act IV) |
| Needle | N6 (Act II) | N10 (Act III) | N14 (Act IV) |
| Weiss | S9 (Act II) | S12 (Act IV; Act II with side quests) | S19 (Act IV) |
| Voron | V5 (Act III) | V10 (Act III) | V15 (Act IV) |

From quest XP alone, players reach about level 18, 26, 33 and 40 by the end of Acts I–IV. **L32 Domain Expansion** needs LL2 with every trader except Voron and Weiss, so it finishes around the middle of Act II.

**Trader stock.** What each trader sells, and which quests unlock what, is in [ASSORTS.md](ASSORTS.md). `tools/build_assorts.py` writes it into the assorts, quest assorts and `AssortmentUnlock` rewards, so a quest's Reward column here doesn't list those unlocks.

## Storyteller side lines (L)

| ID | Trader | Quest | Tasks | Unlocked by | Reward | Quest id | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| L0 | Storyteller | Welcome to RTT2! | Turn in 1 RUB | First quest! | 1000 XP, Q1 | `69bdfba39ea015fa709c681f` | Audited | Unlock status: Complete |
| L1 | Storyteller | Kill Time | Kill any 3 PMCs or Scavs | Q6 | 2500 XP | `6a0b8b6516ab7c2dcc5586cf` | Audited | Sheet: These are optional till first quest; Unlock status: Complete; Hooligan Hunt - Part 2 |
| L2 | Storyteller | Rest In Pieces - Part 1 | Kill PMC with Shotgun, 5 | L1 | 3000 XP, buy Benelli M3, Remington 870 | `6a0b8c6616ab7c2dcc5586d5` | Audited | Fixed: the kill step listed the weapon class id, which never matches; it now lists every vanilla shotgun (`2a9b9c5`).; Unlock status: Complete |
| L3 | Storyteller | Rest In Pieces - Part 2 | Kill PMC with Shotgun, 10 | L2 | 6000 XP, buy KS23, Saiga-12K, Both MPS Auto, | `6a0b8d9216ab7c2dcc5586df` | Audited | Fixed: the kill step listed the weapon class id, which never matches; it now lists every vanilla shotgun (`2a9b9c5`).; Unlock status: Complete; Hooligan Hunt - Part 3 |
| L4 | Storyteller | Rest In Pieces - Part 3 | Kill PMC with Shotgun, 15 | L3 | 8000 XP, Auto Saiga | `6a0b8e9f16ab7c2dcc5586f0` | Audited | Fixed: the kill step listed the weapon class id, which never matches; it now lists every vanilla shotgun (`2a9b9c5`).; Unlock status: Complete; Pistol Whip |
| L5 | Storyteller | Bullet Hose - Part 1 | Kill PMC with SMG, 5 | L1 | 2500 XP, buy Kedr, Kedr B, UZI Pistol | `6a0b8f4516ab7c2dcc5586f8` | Audited | Fixed: the kill step listed the weapon class id, which never matches; it now lists every vanilla SMG (`2a9b9c5`).; Unlock status: Complete; Im Hungry |
| L6 | Storyteller | Bullet Hose - Part 2 | Kill PMC with SMG, 10 | L5 | 5000 XP, buy MP5K,PP19,MP9(2), | `6a0b902116ab7c2dcc558705` | Audited | Fixed: the kill step listed the weapon class id, which never matches; it now lists every vanilla SMG (`2a9b9c5`). Built with Saiga-9 and MP9-N where the design says PP19.; Unlock status: Complete; Apex Predator - Part 1 |
| L7 | Storyteller | Bullet Hose - Part 3 | Kill PMC with SMG, 15 | L6 | 8000 XP, buy SR2M, UMP, UZI Pro SMG | `6a0b90bf16ab7c2dcc558714` | Audited | Fixed: the kill step listed the weapon class id, which never matches; it now lists every vanilla SMG (`2a9b9c5`).; Unlock status: Complete |
| L8 | Storyteller | Bullet Hose - Part 4 | Kill PMC with SMG, 20 | L7 | 12000 XP, buy P90,MP7(2),MPX | `6a0b913c16ab7c2dcc558721` | Audited | Fixed: the kill step listed the weapon class id, which never matches; it now lists every vanilla SMG (`2a9b9c5`).; Unlock status: Complete; Advantage of Range - Part 3 |
| L9 | Storyteller | Pistol Whip - Part 1 | Kill PMC with pistol, 5 | L1 | 3500 XP, buy Rhino(2),Deagle,Mackarov, APB | `6a0b929616ab7c2dcc55872f` | Audited | Unlock status: Complete; Rest In Pieces - Part 2 |
| L10 | Storyteller | Pistol Whip - Part 2 | Kill PMC with pistol, 10 | L9 | 7000 XP, M1911,M45a1, USP,PL-15,P226 | `6a0b93cd16ab7c2dcc55873f` | Audited | Unlock status: Complete; Rest In Pieces - Part 3 |
| L11 | Storyteller | Pistol Whip - Part 3 | Kill PMC with pistol, 15 | L10 | 9000 XP, Glock(3),57 | `6a0b945716ab7c2dcc55874e` | Audited | Unlock status: Complete; Advantage of Range - Part 2 |
| L12 | Storyteller | Advantage of Range - Part 1 | Kill PMC with DMR, 5 | L1 | 1500 XP, SVD, M1A, | `6a0b951416ab7c2dcc55875e` | Audited | Unlock status: Complete; Pistol Whip3 |
| L13 | Storyteller | Advantage of Range - Part 2 | Kill PMC with DMR, 10 | L12 | 3000 XP, G28, SR25, RSASS | `6a0b957816ab7c2dcc558768` | Audited | Kill counter typed Elimination (`c48be06`).; Unlock status: Complete |
| L14 | Storyteller | Advantage of Range - Part 3 | Kill PMC with DMR, 20 | L13 | 6000 XP,SWORD | `6a0b95e816ab7c2dcc558774` | Audited | Design says 20 kills; built with 15. Left as built.; Unlock status: Complete |
| L15 | Storyteller | Dialed In - Part 1 | Kill PMC with Sniper headshots, 2 | L1 | 4000 XP, VPO, M700 | `6a0b964516ab7c2dcc55877c` | Audited | Unlock status: Complete; AR Lover |
| L16 | Storyteller | Dialed In - Part 2 | Kill PMC with Sniper headshots, 4 | L15 | 8000 XP, DVL, T-5000, SV-98 | `6a0b971016ab7c2dcc558787` | Audited | Unlock status: Complete; Back To Basics |
| L17 | Storyteller | Dialed In - Part 3 | Kill PMC with Sniper headshots, 8 | L16 | 10000 XP, TRG,AXMC | `6a0b97bb16ab7c2dcc558794` | Audited | Kill counter typed Elimination (`c48be06`).; Unlock status: Complete; Advantage of Range |
| L18 | Storyteller | Apex Predator - Part 1/2 | Kill Tagilla | L27 | 7800 XP | `6a0b983a16ab7c2dcc55879e` | Audited | Unlock status: Complete; Apex Predator - Part 3 |
| L19 | Storyteller | Apex Predator - Part 2 | Kill Kollantay | L18, L23 | 5600 XP | `6a0b995816ab7c2dcc5587ae` | Audited | Unlock status: Complete; Apex Predator - Part 4 |
| L20 | Storyteller | Apex Predator - Part 3 | Kill Sanitar | L19 | 6800 XP | `6a0b9a2716ab7c2dcc5587b8` | Audited | Unlock status: Complete; Pistol Whip2 |
| L21 | Storyteller | Apex Predator - Part 4 | Kill Goons | L20 | 12300 XP | `6a0b9a8d16ab7c2dcc5587c0` | Audited | Kill counter typed Elimination (`c48be06`).; Unlock status: Complete; Dialed In |
| L22 | Storyteller | Apex Predator - Epilogue | Kill Partisan | L21 | 6500 XP f1 RD assort | `6a0b9b4e16ab7c2dcc5587ce` | Audited | Unlock status: Complete; Dialed In - Part 2 |
| L23 | Storyteller | Apex Predator - Part 2/2 | Kill Killa | L27 |  | `6a0b98ea16ab7c2dcc5587a6` | Audited |  |
| L24 | Storyteller | Restock | Find FIR 1 bandage, 3x small tushonka | L1 | 1000 XP | `6a0bb5cc255fe4bc50f25826` | Audited | Fixed: beef stew hand-in is found in raid, like its find step (`a2cf888`).; Unlock status: Complete; Quest Name Bank |
| L25 | Storyteller | Hooligan Hunt - Part 1 | Kill 5 Scavs on Customs | L1 | XP | `6a0bb658255fe4bc50f2582b` | Audited | Got a Friend in Need \| Euphoric Retribution |
| L26 | Storyteller | Hooligan Hunt - Part 2 | Kill 8 Scavs on Woods or Shoreline at night 21-4 | L25 | XP | `6a0bb6bc255fe4bc50f25833` | Audited | Introductions |
| L27 | Storyteller | Hooligan Hunt - Part 3 | Kill 40 Scavs on any map | L26 | XP | `6a0bb7f9255fe4bc50f25842` | Audited | Hooligan Hunt |
| L28 | Storyteller | I'm Hungry | Handover 3 FIR noodes and 3 FIR Iskra | L27 | XP, Holodilnick bag | `6a0bb873255fe4bc50f2584a` | Audited | Apex Predator - Part 2 |
| L29 | Storyteller | Ammo Lover | Handover 8 boxes FIR ammo | L27 | XP | `6a0bb9e8255fe4bc50f25853` | Audited | Dialed In - Part 3 |
| L30 | Storyteller | Back To Basics | Kill 4 PMCs, 4 Scav with a pistol on Shoreline | L1 |  | `6a0bbb85255fe4bc50f2585a` | Audited | Rest In Pieces |
| L31 | Storyteller | Broad Consensus | Reach rep 2 with all new traders (minus Storyteller) | Q19 |  |  | Skipped | Skipped: intentional, it repeats L32 Domain Expansion by design.; Bullet Hose |
| L32 | Storyteller | Domain Expansion | Reach lv2 rep with all modded traders | Q14 | Unlock all below pt.1 quests, 10k XP | `69f94677a49a5754e709dbae` | Audited | Sheet said "not working": it needs LL2 with Atlas, Needle and Price, who had no quests to raise standing. Reachable once their quests are built.; Sheet: not working; Now needs LL2 with Chimera, Price, Atlas, Xiaoming and Needle. The Voron condition was removed, since he only opens after Q20, and the Weiss condition was removed (2026-12-18) so it comes up sooner; see [Trader loyalty](#trader-loyalty). |
| L33 | Storyteller | Live, Laugh, Love - Part 1 | Turn in FIR: 2x Air Filter, 3x GPU, 5x Hose, 5x ES Lamp | L32 | Hideout Management levels | `69f94739a49a5754e709dbb8` | Audited |  |
| L34 | Storyteller | Live, Laugh, Love - Part 2 | Turn in FIR: 2x AESA, 7x Screws, 7x Bolt, 1x Intelligence Folder, 2x Iskra | L33 | Hideout Management levels | `69f94af1a49a5754e709dbbe` | Audited | Fixed: asks for 2 Iskra (was 1), found in raid (`a2cf888`). |
| L35 | Storyteller | Live, Laugh, Love - Part 3 | Turn in FIR: 1x Vertex, 2x Blue Intelligence, 1x MCC, 4x Toolset, 2x LEDX | L34 | Hideout Management levels (max out) | `69f94bf2a49a5754e709dbc5` | Audited | "MCC" is the Advanced current converter, as intended. |
| L36 | Storyteller | Molecular Assembly - Part 1 | Reach lv2 in each skill: LMG, HMG, Shotguns, Revolvers | L32 | Crafting levels | `69f94ec628f89593eb3bee78` | Audited | Sheet: get rid of hmg |
| L37 | Storyteller | Molecular Assembly - Part 2 | Turn in FIR: 4x Tetriz, 1x BTC, 10x M67 grenade, 5x Weapon Parts, 1x Tank Battery, 3x KEK, 2x Car Battery | L36 | Crafting levels | `69f94f6a28f89593eb3bee7e` | Audited | Fixed: weapon parts find step is found in raid, like the hand-in (`a2cf888`). |
| L38 | Storyteller | Molecular Assembly - Part 3 | Turn in FIR (yes, really): 1m RUB, 100k USD, 100k EUR | L37 | Crafting levels | `69f9502f28f89593eb3bee89` | Audited |  |
| L39 | Storyteller | Running on Empty - Part 1 | Kill 10 PMCs under the effects of stimulants | L32 | Metabolism levels | `69f9feebe53cfbf3b12f0784` | Audited |  |
| L40 | Storyteller | Running on Empty - Part 2 | Turn in FIR: 10x Iskra, 10x Water | L39 | Metabolism levels | `69fa0399e53cfbf3b12f078a` | Audited |  |
| L41 | Storyteller | Running on Empty - Part 3 | Kill 4 PMCs with while wearing PACA and a pompon hat, while light bleeding | L40 | Metabolism levels | `69fa050ce53cfbf3b12f078e` | Audited |  |
| L42 | Storyteller | Safe on Block - Part 1 | Mark all the red computers in the game dev room on Streets | L32 | Immunity levels | `6b025b39e5a6f34252d3f827` | Needs check | Built: mark the 6 red MSI Aegis computers in the Zmeisky 6 game studio office on Streets with new zones `L42_1`-`L42_6` (one per PC; `L42_6` is in the director's office). Immunity 1,000 |
| L43 | Storyteller | Safe on Block - Part 2 | Shoot: 1 PMC in the left leg with a shotgun >50m, 1PMC in the right leg with a shotgun >50m, 1PMC in the torso with a shotgun >65m | L42 | Immunity levels | `6afeb4d643d1cd87c702de21` | Built | Built: shotgun hits on PMCs: left leg at 50 m+, right leg at 50 m+, torso (chest or stomach) at 65 m+ (hits, not kills, as the design says "shoot"). |
| L44 | Storyteller | Safe on Block - Part 3 | Survive with no food and no water for 10 minutes, then survive and extract | L43 | Immunity levels | `6afeb4d7d1605edd10f081e0` | Needs check | Built: a 10-minute HealthEffect counter with both Dehydration and Exhaustion on the stomach, then survive and extract. The HealthEffect timing is my best reading of the client; check it in game Skill reward 2,700, matching the other Part 3s (1,000 + 1,500 + 2,700 reaches Elite). |
| L45 | Storyteller | Dodge Caravan - Part 1 | Get 3 Scav kills with dehydration | L32 | Endurance levels | `69ff8a544a655e862e8149ce` | Audited |  |
| L46 | Storyteller | Dodge Caravan - Part 2 | Kill 10 PMCs using AUG 10-round mag | L45 | Endurance levels | `6a0ce468de041c7f96100a7e` | Audited | Fixed: rewarded Mag Drills; now Endurance like the rest of the line (`ca26ad1`). |
| L47 | Storyteller | Dodge Caravan - Part 3 | Use every flare extract in the game | L46 | Endurance levels | `6a093c1fe8af905ce4402881` | Audited |  |
| L48 | Storyteller | Two Million Year Old Ice Cube - Part 1 | Find and turn in 1x Holodilnik found in raid | L32 | Strength levels | `6ac6dcfea4ca66184b6db860` | Audited |  |
| L49 | Storyteller | Two Million Year Old Ice Cube - Part 2 | Find and turn in 2x Tank Battery fir | L48 | Strength levels | `6ac6dfc0a4ca66184b6db866` | Audited |  |
| L50 | Storyteller | Two Million Year Old Ice Cube - Part 3 | Get 5 melee PMC kills, 10 melee scav kills, while stunned | L49 | Strength levels | `6ac6e036a4ca66184b6db86b` | Audited |  |
| L51 | Storyteller | Flat Life Regen - Part 1 | Kill 10 Scavs while affected by light bleed | L32 | Vitality levels | `69ff946a30c5fd97a1313db6` | Audited |  |
| L52 | Storyteller | Flat Life Regen - Part 2 | Kill Killa while affected with heavy bleed | L51 | Vitality levels | `69ff951930c5fd97a1313dbd` | Audited | Fixed: kill target was empty, so Killa never counted; heavy bleed now counts on the right leg too (`505592c`). |
| L53 | Storyteller | Flat Life Regen - Part 3 | Heavy bleed for 10 minutes, survive and extract | L52 | Vitality levels | `69ff959630c5fd97a1313dc4` | Audited |  |
| L54 | Storyteller | Healthy nor Wealthy nor Wise - Part 1 | Enter all 10 prime-numbered rooms on 3story Dorms (101 103 107 109 113 211 223 307 311 313) in order | L32 | Health, Intellect levels | `6ac6e56ba4ca66184b6db879` | Audited | Description filled in ([PH] after the first line). Added a 10th step for zone `L54_10` (room 313), so all 10 prime rooms in the design are covered. |
| L55 | Storyteller | Healthy nor Wealthy nor Wise - Part 2 | Turn in 10x FIR pineapple juice | L54 | Health, Intellect levels | `6ac6e7e3a4ca66184b6db89b` | Audited | Design says 10 juice; built with 8. Left as built. |
| L56 | Storyteller | Healthy nor Wealthy nor Wise - Part 3 | Kill 6 PMC on Ground Zero between 12:00 AM and 1 AM | L55 | Health, Intellect levels | `6ac6e88ba4ca66184b6db8bf` | Audited |  |
| L57 | Storyteller | Vipassana - Part 1 | Find and Turn in FIR 1x pack Green Tracer 9mm | L32 | Perception, Attention levels | `69fa0ce3c23dface5a239261` | Audited |  |
| L58 | Storyteller | Vipassana - Part 2 | Turn in 20M RUB | L57 | Perception, Attention levels | `69fa298dc23dface5a239266` | Audited |  |
| L59 | Storyteller | Vipassana - Part 3 | Turn in FIR 10 BTC, 5x LEDX, 5x Blue Folder, 5x MCC, 10x pack 9x19 Green Tracer | L58 | Perception, Attention levels | `69fa2a1fc23dface5a23926a` | Audited | Design says 10 packs of green tracer; built with 2, as intended. "MCC" is the Advanced current converter. |
| L60 | Storyteller | A Fart in the Wind - Part 1 | Kill Sanitar at night | L32, Q20 | Covert movement levels | `69ff9c2905b2e8932302412c` | Audited | Fixed: kill target was empty, so no kill counted (`505592c`). |
| L61 | Storyteller | A Fart in the Wind - Part 2 | Kill 4 rogues on Lighthouse at night | L60 | Covert movement levels | `69ffa22805b2e89323024132` | Audited | Fixed: kill target was empty, so no kill counted (`505592c`). |
| L62 | Storyteller | A Fart in the Wind - Part 3 | Kill Killa at night | L61 | Covert movement levels | `69ffcc7f05b2e89323024139` | Audited | Fixed: kill target was empty, so no kill counted (`505592c`). |
| L63 | Storyteller | Kobe - Part 1 | 5 Scav kills with Grenades | L32, Q20 | Throwables | `69ff979dde23b7f4f68f23be` | Audited | Kill counter typed Elimination (`c48be06`). |
| L64 | Storyteller | Kobe - Part 2 | 5 PMC kills with Grenades | L63 | Throwables | `69ff98bfde23b7f4f68f23c3` | Audited |  |
| L65 | Storyteller | Kobe - Part 3 | 5 PMC kills with m67 grenade | L64 | Throwables | `69ff9905de23b7f4f68f23c9` | Audited | Quest id corrected (the sheet had Pulling Doubt 1's). |
| L66 | Storyteller | Pulling Doubt - Part 1 | 10 PMC kills with LMG | L32, Q20 | Mag drills levels | `6a094632ff1eccc62be30e8b` | Audited | Fixed: rewarded Aim Drills; now Mag Drills as designed (`ca26ad1`). Quest id corrected. |
| L67 | Storyteller | Pulling Doubt - Part 2 | 5 PMC kills on left arm, 5 PMC kills on right arm, with LMG | L66 | Mag drills levels | `6a09466eff1eccc62be30e92` | Audited | Fixed: rewarded Aim Drills; now Mag Drills (`ca26ad1`). Quest id corrected. |
| L68 | Storyteller | Pulling Doubt - Part 3 | Kill Kaban in legs with LMG | L67 | Mag drills levels | `6a0946c8ff1eccc62be30e9b` | Audited | Fixed: rewarded Aim Drills; now Mag Drills (`ca26ad1`). Quest id corrected. |
| L69 | Storyteller | As Sly as a Fox - Part 1 | Sell 5 whiskey to Price | L32, Q20 | Charisma levels | `6ac6ec80a4ca66184b6db8c8` | Audited |  |
| L70 | Storyteller | As Sly as a Fox - Part 2 | Sell 20 stims to Needle | L69 | Charisma levels | `6ac6ec81a4ca66184b6db8c9` | Audited |  |
| L71 | Storyteller | As Sly as a Fox - Part 3 | Sell 5 AESA to Weiss | L70 | Charisma levels | `6ac6ec82a4ca66184b6db8ca` | Audited |  |
| L72 | Storyteller | OK Boomer - Part 1 | Turn in 1 FIR bandage | L32, Q20 | Memory Levels | `6ac6fa6ebaae3403037837eb` | Audited | Fixed: had no steps, so it completed on accept; now hands in 1 found-in-raid Army or Aseptic bandage (`837f539`). Step texts: "Find bandage in raid", "Hand over bandage". |
| L73 | Storyteller | OK Boomer - Part 2 | Turn in 20 RUB | L72 | Memory Levels | `6ac6fa91baae3403037837ed` | Audited |  |
| L74 | Storyteller | OK Boomer - Part 3 | Kill 1 PMC | L73 | Memory Levels | `6ac6fdebbaae3403037837f6` | Audited |  |
| L75 | Storyteller | Mashed Potatoes - Part 1 | Find and Turn in 2 Police Batons,2 Cultist Knives FIR | L32, Q20 | Melee levels | `69ffd548ec2ed50f6bc01802` | Audited |  |
| L76 | Storyteller | Mashed Potatoes - Part 2 | Turn in 1 Red Rebel FIR | L75 | Melee levels | `69ffda9dec2ed50f6bc01809` | Audited |  |
| L77 | Storyteller | Mashed Potatoes - Part 3 | Find and Turn in 2 Taiga FIR | L76 | Melee levels | `69ffdb20ec2ed50f6bc0180e` | Audited |  |
| L78 | Storyteller | Under the Knife - Part 1 | Turn in FIR 7x Esmarch, 5x CMS, 4x SRV | L32, Q20 | Surgery levels | `6a14ee45b636566917f0c0fd` | Audited |  |
| L79 | Storyteller | Under the Knife - Part 2 | Turn in FIR 4x of each stim | L78 | Surgery levels | `6a14f097b636566917f0c107` | Audited | Fixed: Meldonin hand-in is found in raid (`a2cf888`). |
| L80 | Storyteller | Under the Knife - Part 3 | Get a kill with the blicky | L79 | Surgery levels | `6a14f2e1b636566917f0c134` | Audited | Fixed: was named a second "Under the Knife - Part 2"; now "Part 3". |
| L81 | Storyteller | Makita, Nikita - Part 1 | Kill 50 PMC | L32, Q20 | Aim Drills levels | `69ffcd72305570df33796f24` | Audited |  |
| L82 | Storyteller | Makita, Nikita - Part 2 | Kill 100 PMC | L81 | Aim Drills levels | `69ffcdb6305570df33796f2a` | Audited |  |
| L83 | Storyteller | Makita, Nikita - Part 3 | Kill 200 PMC | L82 | Aim Drills levels | `69ffcdf4305570df33796f30` | Audited | Design says 200 kills; built with 150. Left as built. |
| L84 | Storyteller | Senior DevOps Engineer - Part 1 | Get 10 PMC kills with an AK, without any dust covers | L32, Q20 | Troubleshooting levels | `6ac6feffbaae3403037837fe` | Audited | Fixed: needs 10 kills (was 1); every dust cover now excludes on its own (they were one group, which never excluded); stray magazine dropped from the AK list (`1623773`). |
| L85 | Storyteller | Senior DevOps Engineer - Part 2 | Sell 5x non-FIR repair kit to Atlas | L84 | Troubleshooting levels | `6ac6ff35baae340303783800` | Audited | Fixed: sells 5 repair kits (was 2) (`1623773`). |
| L86 | Storyteller | Senior DevOps Engineer - Part 3 | Kill Kollantay on Streets with an AK, no dust cover, no sights, no muzzle, and mag size 10 | L85 | Troubleshooting levels | `6ac6ff43baae340303783802` | Audited | Fixed: dust cover, sight and muzzle exclusions now work one by one; takes any AK 10-round magazine (`1623773`). |
| L87 | Storyteller | Fully Vested - Part 1 | Turn in <75 PACA | L32, Q25 | light vest, heavy vest levels | `6a14f73a3de7c9e706e258bb` | Audited |  |
| L88 | Storyteller | Fully Vested - Part 2 | Turn in <75% ghzel | L87 | light vest, heavy vest levels | `6a14f7d03de7c9e706e258c1` | Audited |  |
| L89 | Storyteller | Fully Vested - Part 3 | Turn in <75% Killa Vest | L88 | light vest, heavy vest levels | `6a14f8223de7c9e706e258c7` | Audited |  |
| L90 | Storyteller | Gun Nut - Part 1 | Turn in 1 FIR repair kit | L32, Q25 | Weapon Maintenence levels | `69ffcfb3ce2c12d1a7ec880d` | Audited |  |
| L91 | Storyteller | Gun Nut - Part 2 | Turn in 2 FIR repair kit | L90 | Weapon Maintenence levels | `69ffd2bbce2c12d1a7ec8813` | Audited |  |
| L92 | Storyteller | Gun Nut - Part 3 | Plant a FIR repair kit on reserve (RB-ST), survive and extract | L91 | Weapon Maintenence levels | `6aca8031a26d5245cb767407` | Needs check | Fixed: placement had no zone; now uses `L92` (`d2c7bba`). Step text now names the locked RB-ST room of the vehicle repair center. |
| L93 | Storyteller | Faster Dayo - Part 1 | Kill 5 PMCs with any 10-round mag in the same raid | L32, Q25 | Recoil control | `6aca8288a26d5245cb767413` | Audited | Fixed: listed magazines as weapons, so nothing counted; now 5 PMC kills in one raid with any 10-round magazine fitted (`50c77a1`). |
| L94 | Storyteller | Faster Dayo - Part 2 | Plant 3 stanag 60 round at different spots around reserve Top FLoor Red Gaurd Tower, Black Knight Rooftop Post,White Bishop Rooftop Mortar Position | L93 | Recoil control | `6aca8300a26d5245cb767416` | Needs check | Fixed: the three placements had no zone; now `L94_1`-`L94_3` in step order (`fc2e35a`). Removed "(wip, skip)" from the step texts. |
| L95 | Storyteller | Faster Dayo - Part 3 | Turn in 20x FIR 60-rounder AK mag (the ice cream cones one) | L94 | Recoil control | `6aca830da26d5245cb767419` | Audited | Typed Completion (`fc2e35a`). |
| L96 | Storyteller | The Auto Price - Part 1 | Get 5 headshot Scav kills on Woods with the M700 | L32, Q25 | Bolt action rifle levels | `6aca868aa26d5245cb767427` | Audited |  |
| L97 | Storyteller | The Auto Price - Part 2 | Reach lv3 rep with Price | L96 | Bolt action rifle levels | `6aca86c4a26d5245cb76742a` | Audited | Fixed: asked for standing 3.0; now loyalty level 3 (`73da404`). The step text now reads "Reach level 3 loyalty with Price" (2026-12-18). |
| L98 | Storyteller | The Auto Price - Part 3 | Get 4 headshot kills on raiders on Reserve with the AMX | L97 | Bolt action rifle levels | `6aca86cfa26d5245cb76742d` | Audited |  |
| L99 | Storyteller | Twenty Five Types of Ammo - Part 1 | Kill 10 PMCs on Interchange with pistols | L32, Q25 | Pistol levels | `6aca8948a26d5245cb767438` | Audited | Built: was an empty shell. 10 PMC pistol kills on Interchange, Pistol skill, [PH] text (`8de90da`). |
| L100 | Storyteller | Twenty Five Types of Ammo - Part 2 | Kill all 3 Goons with Pistols | L99 | Pistol levels | `6afeb4d8c6a5128fce27c30d` | Built | Built: kill Knight, Big Pipe and Birdeye with pistols. Named with a hyphen to match Part 1 |
| L101 | Storyteller | Twenty Five Types of Ammo - Part 3 | Kill Killa with Deagle | L100 | Pistol levels | `6afeb4d9dac3c158fcfc2598` | Built | Built: kill Killa with any Desert Eagle Skill reward 2,700, matching the other Part 3s (1,000 + 1,500 + 2,700 reaches Elite). |
| L102 | Storyteller | Revolving Door - Part 1 | Kill 10 PMCs on Woods with Revolvers | L32, Q25 | Revolver levels | `6afeb4db6f9edbb7b51df476` | Built | Built: 10 PMC kills on Woods with revolvers |
| L103 | Storyteller | Revolving Door - Part 2 | Kill 5 raiders with Revolvers | L102 | Revolver levels | `6afeb4dc6346e675182cf535` | Built | Built: 5 Raider kills with revolvers |
| L104 | Storyteller | Revolving Door - Part 3 | Kill Tagilla with Revolvers | L103 | Revolver levels | `6afeb4ddf2a4eee380ba3fd5` | Built | Built: kill Tagilla with a revolver Skill reward 2,700, matching the other Part 3s (1,000 + 1,500 + 2,700 reaches Elite). |
| L105 | Storyteller | P-Chan - Part 1 | Kill 10 PMC in legs with SMG | L32, Q25 | SMG | `6afeb4de41c9d4034ae92cf7` | Built | Built: 10 PMC kills with SMGs, killing shot to a leg |
| L106 | Storyteller | P-Chan - Part 2 | Kill 10 Raiders in legs with SMG | L105 | SMG | `6afeb4e04de1af94186b7bb2` | Built | Built: 10 Raider kills with SMGs, killing shot to a leg |
| L107 | Storyteller | P-Chan - Part 3 | Kill 2 Rogues with SMGs | L106 | SMG | `6afeb4e1b5c5f0dc44687b65` | Built | Built: 2 Rogue kills with SMGs Skill reward 2,700, matching the other Part 3s (1,000 + 1,500 + 2,700 reaches Elite). |
| L108 | Storyteller | Gun - Part 1 | Kill 10 PMCs with M4C9 | L32, Q25 | Assault | `6afeb4e249c73f6e437e9220` | Built | Built: 10 PMC kills with the Colt M4A1. The design's "M4C9" is the M4A1 (confirmed) |
| L109 | Storyteller | Gun - Part 2 | Kill Glukhar with iron sighted ARs | L108 | Assault | `6afeb4e3794f298c02f1b0c6` | Built | Built: kill Glukhar with an assault rifle or carbine that has no optic or red dot (every scope and sight is excluded) |
| L110 | Storyteller | Gun - Part 3 | Kill Priest with ARs | L109 | Assault | `6afeb4e599cc3b4498e62f1d` | Built | Built: kill a cultist Priest with an assault rifle or carbine Skill reward 2,700, matching the other Part 3s (1,000 + 1,500 + 2,700 reaches Elite). |
| L111 | Storyteller | Such Shoot, Many Pellet - Part 1 | Kill 5 Rouges with KS-23 | L32, Q25 | Shotgun | `6afeb4e62ef19923c668ff38` | Built | Built: 5 Rogue kills with the KS-23M |
| L112 | Storyteller | Such Shoot, Many Pellet - Part 2 | Kill 10 PMCs with Sawed off Double Barrel | L111 | Shotgun | `6afeb4e7381b33967fbfc0ab` | Built | Built: 10 PMC kills with the MP-43 sawed-off |
| L113 | Storyteller | Such Shoot, Many Pellet - Part 3 | Kill Shturmann with a Shotgun | L112 | Shotgun | `6afeb4e8a4a7cd859530f896` | Built | Built: kill Shturman with a shotgun Skill reward 2,700, matching the other Part 3s (1,000 + 1,500 + 2,700 reaches Elite). |
| L114 | Storyteller | Tech Tips - Part 1 | Kill 10 Scavs with LMGs | L32, Q25 | LMG | `6afeb4eac3c31838f731b249` | Built | Built: 10 Scav kills with LMGs |
| L115 | Storyteller | Tech Tips - Part 2 | Kill 20 Scavs with LMGs | L114 | LMG | `6afeb4eb2a3eeab74ef5e56f` | Built | Built: 20 Scav kills with LMGs |
| L116 | Storyteller | Tech Tips - Part 3 | Kill 10 PMCs with LMGS NO armor | L115 | LMG | `6afeb4ecbe174ca47841d147` | Built | Built: 10 PMC kills with LMGs while wearing no body armor or armored rig (each is excluded) Skill reward 2,700, matching the other Part 3s (1,000 + 1,500 + 2,700 reaches Elite). |
| L117 | Storyteller | Balance Needed - Part 1 | Kill 10 PMCs with M14 | L32, Q25 | DMR | `6afeb4ed45e216171112aef6` | Built | Built: 10 PMC kills with the Springfield M1A (the design's "M14"; the M1A is the only one in the game) |
| L118 | Storyteller | Balance Needed - Part 2 | Kill Glukhar with M14 | L117 | DMR | `6afeb4ef6c18a18d9022efba` | Built | Built: kill Glukhar with the M1A |
| L119 | Storyteller | Balance Needed - Part 3 | Kill Schturmann with AK50 | L118 | DMR | `6afeb4f0ffaa31f11d47dba9` | Built | Built: kill Shturman with the AK-50 Skill reward 2,700, matching the other Part 3s (1,000 + 1,500 + 2,700 reaches Elite). |
| L120 | Storyteller | Ace's Legacy | Kill all bosses, transiting in between | L32, Q30 | Has to be really good | `6afeb4f10d58e0df0c7b0487` | Built | Built: kill all 11 bosses (Reshala, Killa, Shturman, Glukhar, Sanitar, Tagilla, Kaban, Kollontay, Knight, Zryachiy, Partisan). "Transiting in between" can't be required. Reward: 400,000 XP |

## Main story (Q)

| ID | Trader | Quest | Tasks | Unlocked by | Reward | Quest id | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| Q1 | StoryTeller | Enter Tarkov | Survive and Exctract Shoreline | L0 | 1500 XP, 1 kit worth of stuff | `69cc8e901fda896ea59b50f0` | Audited |  |
| Q2 | StoryTeller | Gathering Supplies | Find FIR 3 medical items, Find 1 drinks, Find 1 Food | Q1 | 2000 XP | `69cc918b2e86c03e1e51974a` | Audited |  |
| Q3 | StoryTeller | Making Contact | Place Beacon on top of weather station in reserve | Q1 | 2300 XP, Chimera | `69cc9aaa1c5ce40c22fa3a8a` | Audited |  |
| Q4 | Chimera | Welcome Back | Survive and Extract Customs | Q3 | 2000 XP, Hideout? if possible | `69cd62bf473d11f1646c2269` | Audited |  |
| Q5 | Chimera | Getting Ahead | Kill 5 scavs on customs | Q4 | 2500 XP, Scav gun barters on chimera | `69cd770045b0c8b5f47878a4` | Audited |  |
| Q6 | Chimera | Terrorgroup? | Find and turn in documents linked to product R&D and testing. On factory office first floor | Q5 | 3000 XP, 65,000 RUB | `69cd7b7345b0c8b5f47878ae` | Audited |  |
| Q7 | Chimera | Getting Connected | Kill 3 PMCs | Q4 | 2500 XP, Fence Quests (set on F1) | `69cd7bf545b0c8b5f47878b3` | Audited |  |
| Q8 | Chimera | Old Pals | Find and turn in FIR 2 Alcohol Bottles, 3 pack of smokes | Q6 | 4000 XP, Price unlock | `69cd7c9645b0c8b5f47878ba` | Audited | Fixed: added the designed 4000 XP (`2a74bda`). |
| Q9 | Chimera | Time to Get Settled | Find FIR 2 nuts, 2 bolts, toolset | Q6 | 2500XP, 500 USD, 500 EUR | `69ce8e2896b54ce3c6d1fa2d` | Audited | Design says 500 USD and 500 EUR; built with 250 each. Left as built. |
| Q10 | Chimera | Load-Bearing Citizen - Part 1 | Find and turn in FIR 2 weapons parts, 3 handguard, 2 grip, Find ground zero weapon bench, machine gun overwatching construction site | Q6 | 5000 XP | `69cedc2dd2a219c316eb1c1e` | Needs check | Fixed: had no start condition; unlocks after Q6 (`8869a47`). Zone `z_q10_gzbench` may be too high to reach. See Check in game. |
| Q11 | Chimera | Load-Bearing Citizen - Part 2 | Hand over: 2 ADAR fir, 1 M4 fir | Q10 | 4500 XP, unlock Atlas | `69cedf01e4cc2cc2742682e2` | Audited |  |
| Q12 | Chimera | Long Time, No See | Find and Turn in 1 Intel Folder | Q6 | 10000 XP, Unlock Xiaoming | `69cee1057c3c785e39999475` | Audited | Fixed: had no start condition; unlocks after Q6 (`8869a47`).; Icon: pointed at a custom image the mod never had, so it now uses vanilla's Friend From the West icon. |
| Q13 | Chimera | Timmy or Stimmy? | Find and Turn in 3 morphine | Q6 | 4800 XP, Unlock Needle | `69cee334142467411393bf91` | Audited |  |
| Q14 | Chimera | The Laboratory | Transit from Customs to Factory, Transit from Factory to Labs, Survive and Extract from Labs | LVL15, Q6, F4, P5, A5, X6, N3 | 5000 XP, Labs Card | `69f27eed7d8e3164fcee106a` | Audited | Finale arc: XP raised from 5,000 to 10,000. |
| Q15 | Chimera | Big Brained | Find Documents regarding labs personnel. Streets terragroup office | Q14 | 6500 XP, 100k RUB | `69f2c4dc5154f1f35e108593` | Audited | Sheet: item spawn is a little glitchy |
| Q16 | Chimera | Routed | Plant Signal Booster on top floor of skeleton overlooking middle of customs | Q15 | 7500 XP, Weiss Unlock | `69f2c5c43a52d68c927c3264` | Audited | Finale arc: XP raised from 7,500 to 15,000. |
| Q17 | Weiss | My Paradise | 6 PMC kills under effect of Obdolbos 1 stim | Q16, A14, F8, P12, X12, N9, S10 | 4000 XP, Trimidol | `69f2c9c8baa27486f24e1267` | Audited |  |
| Q18 | Weiss | My Cherry | Find Red Ledx near X-Ray room streets | Q17 | 6500 XP, Electrtical components x4 | `69f2cb5f01fd39ae97fc0277` | Audited |  |
| Q19 | Xiaoming | My Muse | Find box of Chinese Peptides in labs chem lab near dome. | Q18 | 7500 XP, 300k roubles | `69f2cc7ed59fdbab1391cce5` | Audited |  |
| Q20 | Chimera | Offering to the Eye | Check cultist activity: Woods sunken village, Shoreline cultist Church. Turn in 4 FIR Raven statues | Q19 | 5600 XP, Cultist Knife,Voron Unlock | `69f2ce6bd57bec8bb79b77e1` | Needs check | Fixed: zone `Q20_2` sat on Woods next to `Q20_1`, so both visit steps finished in one spot. Moved it to the Shoreline church to match the design and step text. See Check in game.; Finale arc: XP raised from 5,600 to 25,000. |
| Q21 | Voron | An Eye Cannot Speak | Stash 2 Intelligence in shoreline resort cultist room. | Q20 | 6900 XP, Cultist Funko | `69f2d088179e524ac52d63b0` | Needs check | Zone `Q21` may be too high to reach. See Check in game. |
| Q22 | Voron | The Eye Looks Back | Retrieve Briefcase in the Reserve Bunker Command Offices | LVL25, Q21, F12, P16, A23, X19, N13, L21 | Xp, FLIR Thermal | `6a04b54fee995153b15a3e70` | Audited | Finale arc: XP raised from 2,000 to 8,000. |
| Q23 | Voron | The Case | Plant Golden Rooster, Lion, Cat, Horse, at woods cultist circle by checkpoint | Q22 | Xp, Key to Labrynth first door. | `6a04b6d9ee995153b15a3e7b` | Audited |  |
| Q24 | Voron | My Prayers Are Answered | Retrieve secure folder at woods cultist circle by checkpoint | Q23 |  | `6a07ab1f8ff25d06e48d31e3` | Audited | Sheet: in but broken/half state; Finale arc: XP raised from 1,000 to 8,000. |
| Q25 | Voron | Daedalus' Curse | Hunt down Priest and retrieve a Keycard for Labyrinth, Find and Turn in Keycard (EDIT PRIEST LOOT) Guaranteed Spawn | Q24, V12 | XP, Labrynth keycard itself and barters with Voron | `6a07ab808ff25d06e48d31e8` | Needs check | Fixed: Priest now always carries the Labrys keycard (special loot in `Plugin.cs`), as the sheet asks. See Check in game.; Finale arc: XP raised from 1,000 to 40,000. |
| Q26 | Chimera | Into The Maze | Find Photo Album in main research room | Q25, F14, P20, A30, X25, V20, S21, N17, C10 | Xp, 2 Bitcoins | `6a08bc51ba598c93d9c09fcc` | Audited |  |
| Q27 | Storyteller | Purgatory | Survive and Extract any map | Q26 | XP | `6a08be635562066cb549e1bc` | Audited | Finale arc: XP raised from 1,000 to 10,000. |
| Q28 | Storyteller | Refusal | Kill 20 PMC | Q27 | XP, Demon Stim | `6a08bea35562066cb549e1c1` | Audited | Sheet: 28/29 must fail if other is completed |
| Q29 | Storyteller | Acceptance | Turn in 100 Items | Q27 | XP, Angel Stim | `6a08bf145562066cb549e1c7` | Audited |  |
| Q30 | Storyteller | Thank You For Playing | Turn in 1 RUB | Q28 (completed or failed), Q29 (completed or failed) | XP, 1 Bitcoin | `6a08bfb85562066cb549e1cb` | Audited | Reward: 100,000 XP.; Icon: pointed at a custom image the mod never had, so it now uses vanilla's The Price of Independence icon. |

## Chimera (C)

| ID | Trader | Quest | Tasks | Unlocked by | Reward | Quest id | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| C1 | Chimera | Deja-Vu | Scout locations in ground-zero. Terragroup Office, and Meat truck | Q3 | Chimera Initial ,c18 | `6a0a9e0bdbc8c9a772fad9be` | Audited | Sheet: Trader level .2 each quest; Unlock status: (complete) |
| C2 | Chimera | Brothers in Arms | Kill 3 Rogues on Lighthouse | C1 | XP, 100k RUB | `6a0a9f56dbc8c9a772fad9cc` | Audited | Design says 100k RUB; built with 50k. Left as built. |
| C3 | Chimera | Bird Hunting | Find Diary in helicopter reserver between dorms | C2 |  | `6a0aa03adbc8c9a772fad9d5` | Audited | Fixed: description and step said Lighthouse; the drive spawns on Reserve, so both now say Reserve. |
| C4 | Chimera | Back to the Future | Plant a tarkone directors key outside of the locked door on Customs, plant a water room key outside of the dorms water room | C1 |  | `6a0aa34edbc8c9a772fad9e7` | Audited |  |
| C5 | Chimera | Currency of War | F/T in 1 120 BP and 1 120 BT | C1 |  | `6a0aa18cdbc8c9a772fad9de` | Audited |  |
| C6 | Chimera | Loot Lord - Part 1 | Tool werehouse shoreline | C1 |  | `6a0aaf43ee68f3757a5c85e2` | Audited | Unlock status: (complete) |
| C7 | Chimera | Loot Lord - Part 2 | Train Depot Location (Bunks/PortaPotty) and Hidden Bunker Cultist Circle | C6 |  | `6a0ab08eee68f3757a5c85ec` | Audited |  |
| C8 | Chimera | Loot Lord - Part 3 | Rogue Hunt/ Sniper Hill spot | C7 |  | `6a0ab234ee68f3757a5c85f7` | Audited |  |
| C9 | Chimera | The Gungeon | Black Pawn Bunker(Hideout and weaponcrates) | C3 |  | `6a0ab2daee68f3757a5c8601` | Needs check | Zone `C9` shrunk to the gunsmithing workshop under Black Bishop; description and step say so. See Check in game.; Unlock status: 5ee234c386f77447ee650e32 |
| C10 | Chimera | Loot Lord - Part 4 | Get access to the locked loot room on labrynth and visit it | Q25 |  | `6a0ab38cee68f3757a5c860b` | Audited | Fixed: now unlocks after Q25 only, as designed. |
| C11 | Chimera | Meet God? | Kill Zrachy | L21 | AK-50 unlock and ammo | `6a0d21c5d47f367b5bed547a` | Audited | Fixed: start condition had no quest status; now Apex Predator 4 completed. .50 BMG M21 unlock given LL1 (`1230d6e`). |
| C12 | Chimera | Leg Up - Part 1 | Hand in any 2 FIR reflex/collimator sights (Legs tribute quest) | C11 | Legs Cosmetics | `6a0d22f0d47f367b5bed548b` | Audited | Fixed: now unlocks after C11, as designed. |
| C13 | Chimera | Leg Up - Part 2 | Hand in any 2 FIR 5.45 AKs | C12 | 1st Wave Custom guns | `6a0d2447d47f367b5bed5496` | Audited |  |
| C14 | Chimera | Bi-Lingual - Part 1 | Kill PMC in legs with five seven quest where the text is Russian | LVL20, Q16 | XP 110k Rouble | `6a0d274cd47f367b5bed54b7` | Audited |  |
| C15 | Chimera | Bi-Lingual - Part 2 | Kill Tagilla with UMP 45 | C14 | XP 110k Rouble | `6a0d281bd47f367b5bed54bf` | Audited |  |
| C16 | Chimera | Bi-Lingual - Part 3 | Turn in military Checkpoint key | C15 | XP 110k rouble | `6a0d2895d47f367b5bed54c7` | Audited | Fixed: trader was Prapor, so it showed there; now Chimera (`8edb1f6`). |
| C17 | Chimera | Bi-Lingual - Part 4 | Turn in Dorm Gaurd Desk Key | C16 | XP, SSA AP barter | `6a0d28fcd47f367b5bed54ce` | Audited | Fixed: the SSA AP unlock had no offer; added a cash offer at LL3 (`af19b7e`), now 3,500 RUB a round. |
| C18 | Chimera | Born to Shit, Forced to Wipe | Find 3 TP | C1 | 1 Awl | `6a0d2538d47f367b5bed54a3` | Audited | Fixed: trader was Prapor, so it showed there; now Chimera (`8edb1f6`). |
| C19 | Chimera | Family Jewels | Find 2 Nuts | C18 | 2 Bolts | `6a0d25a5d47f367b5bed54a9` | Audited |  |
| C20 | Chimera | Green Gold | Find 4 RAM Sticks | C8 | 1 bitcoin | `6a0d25fbd47f367b5bed54b1` | Audited | Fixed: now unlocks after C8, as designed. |

## Fence (F)

| ID | Trader | Quest | Tasks | Unlocked by | Reward | Quest id | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| F1 | Fence | Return to the City | Kill 4 PMC on Streets of Tarkov | Q7 | 3200 XP, .10 Fence Rep | `69cf0b9dd7d2715797a83dac` | Audited |  |
| F2 | Fence | Silent Arrival | Kill 2 Bear, 2 USEC with any suppressed weapon | F1 | 4000 XP, .20 Fence Rep | `69cf0c7c185a5729e3c907bf` | Audited |  |
| F3 | Fence | Public Recognition | Mark Old Gas Pumps, Military Check.,top floor red skel, and gaurd house middle of map military areas on Customs | F2 | 5000XP, .15 Fence Rep | `69d1ebe31e775b89a6e4b034` | Audited |  |
| F4 | Fence | Arrest Order | Leave documents case, labs keycard behind guard house in trash, near Crossroads on Customs | F3 | 2500 XP, .20 Fence Rep | `69d2ae36dcdcf1b2b24fefaf` | Audited |  |
| F5 | Fence | Prison Corridor | Mark the sewer corridor on Labs and in the locked kollontay room on streets | F4 | 3000 XP, .25 Fence Rep | `69d2b09e2c0d9a9e7d54f7c1` | Audited |  |
| F6 | Fence | Question of Freedom | Kill 4 Scavs, 4 PMCs | F5 | 4500 XP, .15 Fence Rep | `69d2b175f16f7b56dfcc29f6` | Audited |  |
| F7 | Fence | Kiss at the Gate | Visit 6 gates (or however many) on Streets of Tarkov | F6 | 3000 XP, .10 Fence Rep | `69d2b42386866406273700cb` | Audited |  |
| F8 | Fence | Mightnight Dreary | Kill 5 PMCs with DMRs at night on Woods | F7 | 6000 XP, .30 Fence Rep | `69d2b51e90a2aa5fe6baa113` | Audited | Registered for modded marksman rifles (`287d269`). |
| F9 | Fence | Weak and Weary | Survive 180s with a heavy bleed | F8 | 4000 XP, .20 Fence Rep | `69d2b662895cab8824541f2a` | Audited |  |
| F10 | Fence | Maxwell's Demon | Kill 1 PMC heasdshot, 1 torso, 1 left arm, 1 right arm, 1 left leg, 1 right leg, 1 stomach | F9 | 5000 XP, .30 Fence Rep | `69d2b794e60486f553169c9d` | Audited | Fixed: had no stomach step, and two leg steps had swapped text; now 7 steps matching their text (`2ebf040`). Standing 0.6, design 0.3. |
| F11 | Fence | Sacramentum | Plant 1 M4 on Woods cultist site 1, plant rooster in Shoreline cultist church | F10, Q20 | 6000 XP, .10 Fence Rep | `69d2b9049e4d407d16211b15` | Needs check | Fixed: its Shoreline zone shared the id `F5_2` with Prison Corridor's Streets zone; renamed `F11_2` (`04b4949`). |
| F12 | Fence | White Whale | Kill Kollantay | F11 | 12000 XP, .65 Fence Rep | `69d2ba09925d6e3592c00dd2` | Audited | Standing 0.95, design 0.65. Left as built. |
| F13 | Fence | Neronian Debasement | Give Fence 2000 USD, 2000 Euro, 1M RUB | F12, P6 | 6500 XP, .40 Fence Rep | `69d2bbd26b10b0f1eed6a2ab` | Audited |  |
| F14 | Fence | The Crying of Lot 49 | Plant intelligence in the potted plant in Streets Financial locked room (financial institution locked office key) (F14_1), and the Streets real estate locked room (real estate agency office room key) (F14_2). Kill Reshala. Next, mark 4 different grafitti: Big skelly (F4_3), Outside of Mechanics (F14_4), Big Kitty (F14_5), Big Panda (F14_6) in customs, survive and extract. Then, in different raid, plant a gold chain at ambulance in backyard of Sanitars House in Shoreline (F14_7). Kill Sanitar. | F13 | 15000 XP, 2 Fence Rep | `69d2bd9aae6b63b659469685` | Audited | Icon: pointed at a custom image the mod never had, so it now uses vanilla's Big Sale icon. |

## Atlas (A)

| ID | Trader | Quest | Tasks | Unlocked by | Reward | Quest id | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| A1 | Atlas | Screwed Up | Find 4 packs of screws | Q11 | XP, unlock A3 | `6afeaa3204a15e3fbedf2f2f` | Built | Built: hand in 4 FIR packs of screws. Unlocks when Atlas does (Q11), not L31: L31 needs LL2 with Atlas, which needs Atlas quests first; Sheet: Trader Level .14 each quest; Unlock status: complete (initial Atlas) |
| A2 | Atlas | Deregulated Material | Handover 2x FIR military battery, 3x FIR OFZ shell | Q11 | XP, unlock A4 | `6afeaaf15d1fdb09ec4b2e0d` | Built | Built: hand in 2 FIR tank batteries and 3 FIR OFZ shells. Unlocks with Atlas (Q11), not L31 (see A1); Unlock status: complete (initial Atlas) |
| A3 | Atlas | 500 Cigarettes | Drop 25 pack winstons at near-relax safe on Streets; Plant time 4s each | A1 |  | `6afeaaf28d3229c33858b35c` | Needs check | Built: leave 25 Wilston packs (4 s each) at new zone `A3`, the safe by the hookah lounge (the relaxation room) on Malevicha 5, Streets |
| A4 | Atlas | Close Contact | 2 PMC kills <20meters on Customs | A2 |  | `6afeaaf3c51077a145c068c1` | Built | Built: 2 PMC kills within 20 m on Customs |
| A5 | Atlas | Operation Benchmark | Mark 3 workbenches | A3, A4 |  | `6afeab5a9e8e49793d89e912` | Needs check | Built: mark 3 workbenches with new zones `A5_1`, `A5_2` (Customs; the upstairs bench by the fuel tanks, floor 6.7) and `A5_3` (Streets; the bench near the old factory conveyor belt); unlocks after A3 and A4. Map and benches my choice |
| A6 | Atlas | Civil War on Drugs | Some amount of kills with a status effect | A5 |  | `6afeab5b8e5e78e85f08ab64` | Built | Built: 8 Scav kills while in pain (no painkillers). The design only said "kills with a status effect"; pain fits the anti-drug joke |
| A7 | Atlas | Fraternizing with the Enemy | Some combo quest with Xiaoming (X4-X6) - mark certain things "false intel" | A6 |  | `6afeab5c279977913a65a40b` | Built | Built: plant an Intelligence folder (the "false intel") at Xiaoming's D2 power room on Reserve, zone `X1`, which X1 also uses. The design wanted a combo with X4-X6; this is a simple stand-in. Check the design |
| A8 | Atlas | English Opening - Part 1 | Find and turn in quest item hidden at railway bridge extract on Shoreline | A7 | XP, unlock A9 | `6afeaba6250382525a4cbe0c` | Needs check | Built: find and hand in Atlas' Hidden Shipment, which now spawns at the railway bridge extract on Shoreline (new forced spawn, `shoreline_forced.json`) |
| A9 | Atlas | English Opening - Part 2 | Find and turn in quest items:  one at crash heli, one at USEC camp heli,on Lighthouse | A8 | XP, unlock A10 | `6afeaba7eefdf24932868cba` | Built | Built: find and hand in Secure Folder Case and Secure Folder Case 2 on Lighthouse (their spawns were already in `lighthouse_forced.json`) |
| A10 | Atlas | English Opening - Part 3 | Kill Tagilla, turn in FIR tagilla helm | A9 | XP, unlock Price | `6afeaba8a529a1a8f7e54840` | Built | Built: kill Tagilla and hand in a FIR Tagilla welding mask. The design's reward "unlock Price" is left out on purpose: Q8 already unlocks Price |
| A11 | Atlas | Paramilitary Pasta | Find the "spaghetti corner" - in the reserve food room. Plant a superwater. Then also kill "Spaghetti Joe" aka Gluhkar | A10 |  | `6afeac84d3cd2d70e7794577` | Needs check | Built: visit the existing zone `A11`, then leave a superwater (Canister with purified water) at new zone `A11_2` inside it, and kill Glukhar |
| A12 | Atlas | Training Arc | Level strength to 10 | A11 |  | `6afeac85ca77a07b0c58ff66` | Built | Built: reach Strength level 10 |
| A13 | Atlas | Filler Episode | Finding different figurines: 1x Tagilla, Killa, Reshala | A12 |  | `6afeac863a8863df58c72b03` | Built | Built: hand in 1 FIR Tagilla, Killa and Reshala figurine each |
| A14 | Atlas | Atlas of Worlds | Survive and extract once from every map, including Labs (not labyrinth) | A13, Q14 | Unlock all maps? Maybe Labs card? or labs barter? | `6afeac8722c2567678149911` | Built | Built: survive and extract from every map (Labyrinth excluded); rewards a Labs keycard and unlocks Atlas LL1 offers for the 6 vanilla map items: Factory, Customs, Woods, Shoreline, Health Resort and Interchange (10k-20k RUB, my prices). No other map has a map item |
| A15 | Atlas | 5ive Se7en | Get 25 kills with the fiveseven | A14 |  | `6afeac88cb4d67ecd471d942` | Built | Built: 25 kills of any kind with either Five-seveN |
| A16 | Atlas | Griner! | Kill 4 Scav with grenades, kill 4 PMCs with grenades | A15 |  | `6afeac896f9bce1302340a86` | Built | Built: 4 Scav and 4 PMC kills with hand grenades (the base game's Grenadier list) |
| A17 | Atlas | Form Over Function | Kill enemies with anime girl sight (or placeholder, specific reflex) | A16 | Some assort unlock | `6afeac8ac71e4a2ce2ffcb03` | Built | Built: 10 PMC kills with a Holosun HS401G5 fitted, a stand-in for the anime sight. Unlocks Atlas LL1 offers for the Holosun HS401G5 and Walther MRS reflex sights at 5,000 RUB each |
| A18 | Atlas | Eyes On The Prize | Kill enemies with other anime girl sight - slightly harder (or placeholder, specific reflex) | A17 | Some assort unlock | `6afeac8b3b75d5799d2a8891` | Built | Built: 15 PMC kills with a Trijicon SRS-02 fitted, a stand-in for the second anime sight. Unlocks Atlas LL1 offers for the Trijicon SRS-02 and Trijicon RMR reflex sights at 5,000 RUB each |
| A19 | Atlas | Oh, The Games People Play | Hand over 3 FIR Tetris | A14 |  | `6afeac8dfd988952514ff7dc` | Built | Built: hand in 3 FIR Tetriz |
| A20 | Atlas | Frequent Flier | Plant 30 USD then plant marker, on each UAV on Shoreline | A19 |  | `6afead0e1fb1863eb6a1b86e` | Needs check | Built: at each of the two crashed MQ-1 drones on Shoreline, leave 30 USD and then place an MS2000 marker (new zones `A20_1`, `A20_2`, one per drone, used by both steps) |
| A21 | Atlas | Awkward Assembly - Part 1 | Gun builder quest, but with absurd (not hard just funny) requirements | A18 | Some assort unlock | `6b0262b2749cb622193b2ffc` | Needs check | Built: hand in a Glock 17 with a 50+ round magazine and at least one stock, suppressor, tactical device and compact reflex sight; unlocks a Glock SGM 50-round drum offer at Atlas LL1 (9k RUB, my price). The idea's foregrip and 4x scope can't fit a Glock, so a suppressor, tactical device and compact red dot stand in |
| A22 | Atlas | Awkward Assembly - Part 2 | Gun builder quest, but with absurd (not hard just funny) requirements | A21 | Some assort unlock | `6b0262b35a80baad6c24abb0` | Needs check | Built: hand in an infantry Mosin with the ProMag Archangel OPFOR chassis, a suppressor, a flashlight and a tactical device (the laser), weighing 7 kg or more (about 8 kg is the most a build reaches, so 7 kg needs a big scope and the long barrel); unlocks a Mosin Archangel chassis offer at Atlas LL1 (21k RUB, my price). No foregrip fits a Mosin, so it's left out |
| A23 | Atlas | Awkward Assembly - Part 3 | Gun builder quest, but with absurd (not hard just funny) requirements | A22 | Some assort unlock | `6b0262b57ea2ad1950912ecd` | Needs check | Built: hand in an AK-74 with the RPK-16 95-round drum, a rifle scope (the Scope category: variable riflescopes, not prism or reflex sights) and a suppressor, ergonomics 20 or less; unlocks an RPK-16 95-round drum offer at Atlas LL1 (36k RUB, my price). The AK-74 has no barrel slot, so the idea's "longest barrel" is left out |
| A24 | Atlas | Light Reading | Hand in 3 FIR books. Then, mark 3 good reading spots on Streets (zone TBD). | A20 |  | `6afead9c40832f9c22c4b3e9` | Needs check | Built: hand in any 3 FIR books, then visit 3 reading spots on Streets: new zones `A24_1` (Pinewood Hotel lobby sofas), `A24_2` (School No. 30), `A24_3` (armchair in Concordia apartment 8, overlooking the basketball court) |
| A25 | Atlas | Packet Loss | 10 headshots with DMR from >100m | A24 |  | `6afeada403382817c436d262` | Built | Built: 10 headshot kills with a marksman rifle from 100 m or more. Registered under the Marksman category so modded DMRs count |
| A26 | Atlas | Hitscan - Part 1 | 5 kills with snipers >100m | A25 |  | `6afeada548b82fcfce03670d` | Built | Built: 5 kills with a bolt-action rifle from 100 m or more. Registered under the Sniper category so modded bolt guns count |
| A27 | Atlas | Hitscan - Part 2 | 5 kills with snipers >250m | A26 |  | `6afeada6119f6aae527fe2f7` | Built | Built: 5 kills with a bolt-action rifle from 250 m or more. Registered under the Sniper category so modded bolt guns count |
| A28 | Atlas | Meet Your Maker | Visit the 3 water treatment roofs on (First,Second,Third) Lighthouse, then transit to Shoreline, find a package in the Heli at resort, and extract via Vehicle extract | A27, A23 |  | `6afeadae24543451782f7b1a` | Needs check | Built: visit the existing roof zones `A28_1`-`A28_3` on Lighthouse, transit from Lighthouse (any transit counts: the game can't require the Shoreline one), find the Case For Atlas at the resort helicopter (new forced spawn in `shoreline_forced.json`), extract via the Shoreline vehicle extract, hand in the case |
| A29 | Atlas | God's Child, Herself | Retrieve Misato Bodypillow in the Relax Lounge | A28 |  | `6b027129c923e850de1f3663` | Needs check | Built: find the new Misato Bodypillow quest item (placeholder: a Cat figurine clone, 1x3) in the hookah lounge on Malevicha 5, Streets, and hand it in. Needs a custom model (see the to-do in Open design questions) |
| A30 | Atlas | All Comes Tumbling Down | Retrieve Lance of Longinus from the Red labs room | A29 |  | `6b02712f4a66d964fcc3170c` | Needs check | Built: find the new Lance of Longinus quest item (placeholder: a Pointy guy figurine clone, 1x4) in the Lab's security arsenal (R23, red keycard) and hand it in. Needs a custom model (see the to-do in Open design questions) |

## Xiaoming (X)

| ID | Trader | Quest | Tasks | Unlocked by | Reward | Quest id | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| X1 | Xiaoming | Háo Jiǔ Bu Jiàn | Mark D2 power room on reserve, kill 3 raiders, extract via D2 (not all same raid) | Q12 |  | `6afeb12a489c2c15bdef16e4` | Built | Built: mark the D2 power room (existing zone `X1`, also used by A7), kill 3 Raiders on Reserve, extract via D2 (`EXFIL_Bunker_D2`). Starts when Q12 is done; Sheet: Trader level .16 each quest |
| X2 | Xiaoming | Silk Road | Mark some stuff on the shoreline road, and train | X1 |  | `6afeb12d8a2bf95dc3c703aa` | Needs check | Built: mark new zones `X2_1` (barricaded intersection by the gas station) and `X2_2` (train cars by the railway bridge) on Shoreline. Spots my choice |
| X3 | Xiaoming | Silk Road - Part 2 | Plant drug packages (stims) (Injector Cases?) at 5 locations around Shoreline | X2 |  | `6afeb133df04bdf8630f0ccf` | Needs check | Built: plant any stimulant at 5 new zones on Shoreline: `X3_1` behind the tire pile on the pier, `X3_2` top floor of the weather station radar array, `X3_3` behind the village general store counter, `X3_4` gas station, `X3_5` bus station office (stims instead of Injector Cases, which are rare and pricey) |
| X4 | Xiaoming | Better Without | Kill quest; ends up being Atlas's guys | X3 |  | `6afeb134f4a03ce7764de4bc` | Built | Built: kill 10 USEC PMCs anywhere (the "Atlas's guys" twist is in the text) |
| X5 | Xiaoming | Better Without - Part 2 | Kill quest (similar but distinct) - certain map/faction | X4 |  | `6afeb13573c586a224470329` | Built | Built: kill 10 Rogues on Lighthouse (faction and map my choice) |
| X6 | Xiaoming | Delay, Deny, Defend | Break into some healthcare building and somehow get back at Atlas | X5 |  | `6b025b1d71067db8be11b529` | Needs check | Built: find the new Faulty Gunpowder quest item (spawns on the desk in the Tarcone director's office, Customs), plant it at new zone `X6` (X-ray control room, 2nd floor of the Zmeisky 4a polyclinic on Streets; needs the X-ray room key), then survive and extract from Streets |
| X7 | Xiaoming | Eastern Medicine | Find some med things | X6, N6 |  | `6afeb137d0c21ba797f7842d` | Built | Built: hand in 3 FIR Golden Star balm and 2 FIR Analgin. |
| X8 | Xiaoming | Jade Idol | Whatever the living high not a crime part 2 items are, turn in FIR | X7 |  | `6afeb138974a4842a8a976d1` | Built | Built: hand in the items of Ragman's Living High is Not a Crime - Part 2: 3 antique teapots, 2 antique vases, 1 Axel parrot, 2 Raven figurines, all FIR |
| X9 | Xiaoming | Concussion Tested | Get headshot while wearing a Killa helm, survive and extract same raid | X8 |  | `6afeb13982735cde65f1a9dc` | Needs check | Built: 5 headshot kills while wearing the Killa Edition Maska-1SCh, counted only on raids you survive. Reworded from "get headshot": there's no condition for being shot |
| X10 | Xiaoming | Transfer Student | Reach lv5 attention, lv7 intellect | X9 |  | `6afeb13a3774896637aeac6a` | Built | Built: Attention 5 and Intellect 7 |
| X11 | Xiaoming | Chain of Custody - Part 1 | Kill 4 raiders in the Reserve command bunker. Find and turn in questpackage in control room. | X10 |  | `6afeb13c3f6f4344292a740d` | Needs check | Built: kill 4 Raiders inside new zone `X11_K` (command bunker; a visit zone, which counts for in-zone kills), then find and hand in the Wrapped Package already spawned in the control room |
| X12 | Xiaoming | Chain of Custody - Part 2 | Mark 6 AA tanks on Reserve(First,Second.Third, Fourth,Fitfth,Sixth), then kill 4 Scavs in the command bunker | X11 |  | `6afeb13d0b3253232fabbc6b` | Built | Built: mark the 6 AA guns (existing zones `X12_1`-`X12_6`), then kill 4 Scavs in the command bunker (zone `X11_K`) |
| X13 | Xiaoming | The Sun Never Sets - Part 1 | Reach lv3 with Price, turn in 1500 USD | X12 |  | `6afeb13eecfd8429da8bf49a` | Built | Built: Price loyalty level 3 and hand in 1500 USD |
| X14 | Xiaoming | The Sun Never Sets - Part 2 | Kill 3 BEAR on Lighthouse from 1900-2400, and turn in 3 BEAR dogtags | X13 |  | `6afeb13fc02ceecb190f670f` | Built | Built: kill 3 BEAR on Lighthouse between 19:00 and 24:00, hand in 3 BEAR dogtags (any level) |
| X15 | Xiaoming | Better Red Than Dead | Plant Bitcoin in Asian themed resturant on streets | X14 |  | `6afeb14136d4b397d4079646` | Needs check | Built: plant a Physical Bitcoin at new zone `X15` (the Chinese/sushi/ramen stands in the Klimov food court on Streets) |
| X16 | Xiaoming | Triple Gem - Part 1 | (Kill Sanitar OR Kill Killa OR Kill any of the goons) and survive and extract, same raid | X10 |  | `6afeb142d837bdb1a9565910` | Built | Built: kill Sanitar, Killa or any Goon, counted only on a raid you survive |
| X17 | Xiaoming | Triple Gem - Part 2 | Kill 10PMC with deagle. Turn in 10 dogtags. | X16 |  | `6afeb1433ba3052a0c3570eb` | Built | Built: 10 PMC kills with any Desert Eagle, then hand in 10 PMC dogtags (BEAR or USEC) |
| X18 | Xiaoming | Glory to CCP - Part 1 | Locate the location of Xiaoming's friend on Streets, survive and extract | X17 |  | `6afeb145ae8bee9710397df9` | Needs check | Built: visit new zone `X18` (an apartment in Chekannaya 15), then survive and extract on Streets |
| X19 | Xiaoming | Glory to CCP - Part 2 | Locate the place of work of Xiaoming's friend on Streets, find the package, survive and extract, turn in | X18 |  | `6afeb1468cdb28cc9fa9b95c` | Needs check | Built: visit new zone `X19` (Transtechexport offices), find the Wrapped Package (new forced spawn there in `TarkovStreets_forced.json`), extract, hand it in |
| X20 | Xiaoming | Chinatown | Visit all the restaurants on Streets of Tarkov, and mark their front doors | X19, X15 |  | `6afeb14a0c36dcb8fefae761` | Needs check | Built: mark the front of 4 Streets restaurants with new zones `X20_1` (Beluga), `X20_2` (Brodion restopub), `X20_3` (Burger Spot at the Pinewood), `X20_4` (Burger Spot, Nizhnyaya Sadovaya). Marking means visiting, so there's no separate visit step |
| X21 | Xiaoming | Gotcha, Gatcha | Plant 3 gas cans and 3 matches in the Game Dev room on streets, including one in the locked room. Survive and extract. | X20 |  | `6b025b261eba387b5050e092` | Needs check | Built: plant a fuel can (Expeditionary or Metal fuel tank) and Hunting matches at each of 3 new zones: `X21_1` (open-plan office), `X21_2` (kitchen), `X21_3` (lobby of the hookah lounge on Malevicha 5, the relaxation room), then survive Streets |
| X22 | Xiaoming | Shishi | Turn in 2 FIR Lion statues | X21 | Leads to Chimera unlock somehow | `6afeb14b26031308ba2bac1d` | Built | Built: hand in 2 FIR Bronze lion figurines. The "leads to Chimera unlock" reward is left out on purpose |
| X23 | Xiaoming | Tourist - Part 1 | Visit multiple locked rooms on Customs (touring good loot spots): trailer park cabin, new gas locked room, dorms 314, customs office key | X20 |  | `6afeb14cfef9fd9b3cc6e709` | Built | Built: visit the existing zones `X23_1`-`X23_4` on Customs. `X23_4` is now the Tarcone director's office (was the customs office room) |
| X24 | Xiaoming | Tourist - Part 2 | Visit multiple locked rooms on Shoreline: tape key, W222, E306, HEP Station  Key | X23 |  | `6afeb151cb463707e9aac116` | Needs check | Built: visit new zones on Shoreline: `X24_1` W222, `X24_2` E306, `X24_3` HEP station (the Hydro_electro room), `X24_4` east wing room 110 (opened by the Health Resort office key with a blue tape; the base game's `place_meh_sanitar_room` sits inside it) |
| X25 | Xiaoming | Tourist - Part 3 | Mark inside all Reserve marked rooms RBPKPM, rbbkmr,RBVOMR | X24, X22 |  | `6afeb15236c9c8c80ffb347e` | Built | Built: mark inside the 3 Reserve marked rooms (existing zones `X25_1`-`X25_3`) |

## Price (P)

| ID | Trader | Quest | Tasks | Unlocked by | Reward | Quest id | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| P1 | Price | Stocking Up | Find 1 FIR Vodka, 1 FIR Whisky | Q8 |  | `6afeaf7915530ff37817d47a` | Built | Built: hand in 1 FIR vodka (either Tarkovskaya) and 1 FIR Dan Jackiel whiskey. Starts when Q8 (which unlocks Price) is done; Sheet: Tradr Level .2 each quest |
| P2 | Price | Bad For You, Good For Me | Find 4 each type cigarette FIR | P1 |  | `6afeaf7a33a7614fcee60d8a` | Built | Built: hand in 4 FIR packs of each of the 4 cigarette brands |
| P3 | Price | Fish and Croutons | Turn in 3 Spratz and 3 Croutons | P2 |  | `6afeaf7b5d9bf914aedf59e7` | Built | Built: hand in 3 cans of sprats and 3 packs of rye croutons (either kind), not FIR (the design says "turn in") |
| P4 | Price | Priced In | Plant USD in the financial buildings (both) and the housing building, survive and extract same raid | P3 |  | `6afeaf7e14cddbc37e5b808e` | Needs check | Built: plant a stack of dollars at new zones `P4_1` (Tarbank, Primorskiy 52), `P4_2` (financial office, Nikitskaya 10), `P4_3` (Cardinal apartment complex grocery store), then survive and extract on Streets. "Same raid" isn't enforced: the game keeps plants across raids |
| P5 | Price | Priced Out | Mark 1,5,9,13 IDEA cash registers on Interchange then kill 5 scavs in same session | P4 |  | `6afeaf7f2f64c84788159743` | Built | Built: mark the 4 IDEA registers (existing zones `P5_1`-`P5_4`), then kill 5 Scavs on Interchange |
| P6 | Price | New Money | Plant bitcoin on A streets ATM, survive and extract same raid | P5 |  | `6afeaf811df12fad34fa7faa` | Needs check | Built: plant a Physical Bitcoin at new zone `P6` (street ATM outside the Pinewood Hotel), then survive and extract on Streets |
| P7 | Price | In Another Life | Kill 20 PMCs | P6 |  | `6afeaf82f98010fd7f8a2add` | Built | Built: kill 20 PMCs anywhere |
| P8 | Price | Check Please | Pick up 2 packages on Interchange tables Kiba Outer and Kiba Inner. Found 3 FIR Iskra, 3 some beverage, 1 other beverage. | P7 |  | `6afeaf8392e87e3a862e3c5a` | Built | Built: hand in the 2 Packages on Interchange (forced spawns at the Kiba tables were already in place), 3 FIR Iskra, 3 FIR Ice Green tea and 1 FIR Pevko beer (the two beverages are my pick) |
| P9 | Price | Table for Two | Plant iskra/wine/vodka on tables in certain maps | P8 |  | `6afeaf86b4ce126563a95994` | Needs check | Built: plant wine at new zone `P9_1` (Beluga VIP room, Streets), an Iskra at `P9_2` (middle tables in the IDEA cafe, Interchange), vodka at `P9_3` (metal table in the Customs garages; the dorms are all inside a Jaeger plant zone). Maps and tables my choice |
| P10 | Price | Vlone Vever | Plant rigs in certain interchange store Avokado, Dino Clothes | P9 | unlock rig/gear sell | `6afeaf8746258ee20b284c22` | Needs check | Built: plant any chest rig at the existing zones `P10_1` (Avokado) and `P10_2` (Dino Clothes, whose negative scale was made positive). Unlocks Price LL1 offers for 3 mid-tier rigs: Direct Action Thunderbolt chest rig (26k RUB), Shellback Tactical Banshee plate carrier with its standard plates (72k) and 6B5-15 Uley armored rig (59k), my prices |
| P11 | Price | Louis and Clarks | Get kills near Adiik Shoe Store | P10 | unlock backpack sell | `6afeaf89baacdcc253b108de` | Built | Built: 8 kills of any kind inside the existing kill zone `P11` (Adik). Unlocks Price LL1 offers for 3 backpacks: Flyye MBSS (19k RUB), Oakley Mechanism (56k) and Eberlestock F5 Switchblade (59k), my prices |
| P12 | Price | King of Burgers | Visit All burger spot locations in the game (Interchange) | P11 |  | `6afeaf8a8816157535cee653` | Needs check | Built: visit the existing zone `P12_1` (Burger Spot) and new zone `P12_2` (the west wing burger houses), the only two I found on Interchange |
| P13 | Price | Courtesy Call - Part 1 | Going around streets looking for a bowling alley (gta4 callback) | P8 | XP, P14 | `6afeaf8d32d5bcdb98c8c596` | Needs check | Built: visit new zones `P13_1` (Cinema), `P13_2` (Sportmarket), `P13_3` (Klimov mall) on Streets |
| P14 | Price | Courtesy Call - Part 2 | Going to customs looking for a bowling alley (Fortress) | P13 | XP, P15 | `6afeaf8f7757bef5904f3c49` | Built | Built: visit the existing zone `P14` (the long hall in the middle of the Fortress's ground floor, Customs) |
| P15 | Price | Courtesy Call - Part 3 | Looking on interchange for a bowling ball in the mall | P14 | XP, P16 | `6afeaf907133ee697372bbf9` | Built | Built: visit the existing zone `P15` (Interchange mall). No bowling ball item exists, so this is a search-only step |
| P16 | Price | Courtesy Call - Part 4 | One final other map (looking for bowling alley with some sort of twist) Find Bowling Ball? | P15 | Good XP and good item | `6b026f83e15e26da114c4e91` | Needs check | Built: find the new Bowling Ball quest item (spawns in the 2nd-floor lounge of the resort's east wing on Shoreline), kill 10 Scavs on Shoreline in one raid (the "ten pins", my twist), then hand in the ball. Rewards 1.5x the usual XP for its place in the chain and 2 Physical Bitcoins (the "good item", my pick) |
| P17 | Price | Last Call | Plant 1 vodka, 1 Beer, 1 Whiskey in bar on streets | P16, P12 |  | `6afeaf9133bb6de0ee92554e` | Needs check | Built: plant a vodka, a Pevko and a Dan Jackiel at new zone `P17` (bar of the Brodion restopub, Zmeiskiy 3). |
| P18 | Price | The Pie? It's Far Too Hot | First: find and hand in FIR: 1x piece of plexiglass, 1x IEA Mil-Optics KH/F 34mm one-piece magmount, and mark inside Dorms Marked/314 | P17 |  | `6afeaf921cf748b4f280276b` | Built | Built: hand in 1 FIR plexiglass and 1 FIR KH/F 34mm magmount, then mark inside dorm 314 (existing zone `P18`) |
| P19 | Price | The Good Stuff | Find and Turn in 3 Moonshine | P18 |  | `6afeaf948ff3d3b964b1c9d8` | Built | Built: hand in 3 FIR Fierce Hatchling moonshine |
| P20 | Price | Superman | Find and Turn in 5 Super Water | P19 |  | `6afeaf951086f357132cb2f2` | Built | Built: hand in 5 FIR canisters of purified water |

## Needle (N)

| ID | Trader | Quest | Tasks | Unlocked by | Reward | Quest id | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| N1 | Needle | Soylent Green | Use any ETG | Q13 |  | `6afeb234cb77e2b4b8877a8b` | Needs check | Built: use an eTG-c in raid (a UseItem counter: the client supports it, but no base quest uses one, so check it in game). Starts when Q13 is done; Sheet: Trd LV .24 |
| N2 | Needle | Soylent Orange | Use any L1 | N1 |  | `6afeb235e23e31936618763b` | Needs check | Built: use an L1 in raid (UseItem counter, as N1) |
| N3 | Needle | I Can't Aim | Find and Turn In 1 Ledx | Q13 | Xp, Graphics Card | `6afeb23798a1535593639753` | Built | Built: hand in 1 FIR LEDX (either version); rewards a Graphics card as the design asks. Starts when Q13 is done |
| N4 | Needle | Poor Man's Propital | Find and Turn in 4 Adrenaline | N3 |  | `6afeb238aefd9379c8e404c7` | Built | Built: hand in 4 FIR Adrenaline injectors |
| N5 | Needle | Blue Bloods | Find and turn in 2 Perftorin | N4 |  | `6afeb2395d14cdd6e4e24f65` | Built | Built: hand in 2 FIR Perfotoran |
| N6 | Needle | Alchemical Magic | Find and turn in 4 meds and 1 Propitol | N5 |  | `6afeb23a85305c13a0bd3eea` | Built | Built: hand in 4 FIR Salewa and 1 FIR Propital (the "4 meds" are my pick: Salewa) |
| N7 | Needle | Marathon Dose - Part 1 | Transit from Ground Zero to Interchange, survive and extract | Q13 |  | `6afeb23b4b547e3d2395b166` | Needs check | Built: transit Ground Zero to Streets, then Streets to Interchange, then survive and extract on Interchange. Changed from a direct GZ to Interchange transit, which doesn't exist. The game can't require a transit's destination, only its start map |
| N8 | Needle | Marathon Dose - Part 2 | Transit from Interchange to Woods, survive and extract | N7 |  | `6afeb23c2ddd831463275c12` | Needs check | Built: transit Interchange to Customs to Factory to Woods, then extract on Woods. Changed from a direct Interchange to Woods transit, which doesn't exist |
| N9 | Needle | Marathon Dose - Part 3 | Transit from Woods to Shoreline, survive and extract | N8 |  | `6afeb23d2a7c8e0c00d6d0d8` | Needs check | Built: transit Woods to Lighthouse to Shoreline, then extract on Shoreline. Changed from a direct Woods to Shoreline transit, which doesn't exist |
| N10 | Needle | Inject Me Scotty | Find and Turn in 3 CALOK | N6 |  | `6afeb23e0e3afc1378c882cd` | Built | Built: hand in 3 FIR CALOK-B |
| N11 | Needle | It's Wrapping Time | Find and Turn in 2 Military Bandages | N10 |  | `6afeb23f6170d8e41c7b7376` | Built | Built: hand in 2 FIR Army bandages |
| N12 | Needle | Poppin a Proppie | Find and Turn in 3 Propitol | N11 |  | `6afeb240ed141d1c7383a66e` | Built | Built: hand in 3 FIR Propital |
| N13 | Needle | Much Needed Shipment | Find the box containing injectors cases | N12, X3 |  | `6afeb242101f2b1cfb4f0f6f` | Needs check | Built: hand in 1 FIR Injector case (the base item). The sheet's custom "Injectors Case Shipment" item `69bb46282a87c0f36004a252` doesn't exist in `db/CustomItems`; the text now calls it a small case |
| N14 | Needle | Drug Buddies | Kill Reshala and 10 scavs in one raid | N9 |  | `6afeb2439f394137d8e78acf` | Built | Built: kill Reshala on Customs, and 10 Scavs on Customs in one raid. The game can't tie the two counters to the same raid, so only the Scav count is per raid |
| N15 | Needle | Soundcloud Soliloquy | Look for 50 Cent bibliography on Interchange room Toy/book store | N14 |  | `6afeb2449c22ac69eeab59c8` | Needs check | Built: visit the existing zone `N15` (toy/book store), find and hand in the Rap Journal, which now has a forced spawn in that store (`interchange_forced.json`) |
| N16 | Needle | This Cranker is Crazy | Kill 5 Scavs on the island near the washed up tanker on Shoreline | N15 |  | `6afeb2464da4ce9f9566d21a` | Needs check | Built: kill 5 Scavs inside new zone `N16` (the island and the stranded ship on Shoreline) |
| N17 | Needle | The Gig is Up | Plant Vodka on the stage in the theatre on streets | N16 |  | `6afeb248416e39c98e4dbefe` | Needs check | Built: plant a vodka at new zone `N17` (front of the cinema main hall, Streets) |

## Voron (V)

| ID | Trader | Quest | Tasks | Unlocked by | Reward | Quest id | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| V1 | Voron | Welcome to the Family - Part 1 | Kill 20 PMCs between 2200-600 | Q20 | XP, Cultist Knife Barter | `6afeb323c44ae2aae78f9530` | Built | Built: 20 PMC kills between 22:00 and 06:00; unlocks a Cultist knife barter at Voron LL1 (1 moonshine + 1 Raven figurine, my pick). Starts when Q20 is done; Sheet: trd lvl .2 |
| V2 | Voron | Welcome to the Family - Part 2 | Plant 2 GPUS Dorms Marked | V1 | XP, 10 Power Supplies,Lighthouse Encoder, Hideout Craft to encode DSP | `6afeb3258349e093f30637a2` | Needs check | Built: plant 2 graphics cards (2 plants) at the existing zone `V2` (dorm 314); rewards 10 Power supply units, a Digital secure DSP radio transmitter, and unlocks a craft to encode it: a copy of the base game's Intelligence Center level 2 DSP craft (DSP + electronic components, Secure Flash drive V3 and screwdriver as tools, 12 h) in `db/CustomHideoutRecipes/dsp_radio_transmitter.json`, locked behind V2. Check in game that the craft appears after V2; Unlock status: XP, DSP, Radio Frequency thing, and hideout craft |
| V3 | Voron | Welcome to the Family - Part 3 | Visit the Lighthouse and talk to lightkeeper | V2 | XP, 1 GPU, | `6afeb326a715d788320efccd` | Built | Built: visit the existing zone `V3` (Lightkeeper's island); rewards 1 Graphics card; Unlock status: XP, |
| V4 | Voron | Welcome to the Family - Part 4 | plant 1 bitcoin on woods bunker circle | V3 | XP, Digital secure DSP radio transmitter TEST THIS | `6afeb327486ca79d3ba87bd3` | Needs check | Built: plant a Physical Bitcoin at the existing zone `V4` (Woods bunker circle); rewards a Digital secure DSP radio transmitter (the design says to test this one) |
| V5 | Voron | Welcome to the Family - Part 5 | Plant 1 Yellow Card, 1 injectors case on lighthouse marked room | V4 | XP | `6afeb3283c1a437f7c92d6ef` | Built | Built: plant a Labs yellow keycard and an Injector case at the existing zone `V5` (Lighthouse marked room) |
| V6 | Voron | Welcome to the Family - Part 6 | Kill 1 PMC with cultist Knife | V5 | XP, M80A1 barter | `6afeb329a6457b3b32f01cc1` | Built | Built: kill 1 PMC with the Cultist knife; unlocks a 7.62x51 M80A1 offer at Voron LL2 (900 RUB each, 120 per restock, my numbers) |
| V7 | Voron | The Eye Requires Meat | Visit 3 meat-related places on different mapos | V6 |  | `6afeb32db4cf3d8c29043e19` | Needs check | Built: visit new zones `V7_1` (Black Bishop kitchen meat locker, Reserve), `V7_2` (pig carcasses in the scav town, Woods), `V7_3` (resort cold storage, Shoreline) |
| V8 | Voron | The Eye Requires Bliss | find and turn in 10 painkillers | V7 |  | `6afeb32ea08f5705cab4abc8` | Built | Built: hand in 10 FIR Analgin painkillers |
| V9 | Voron | The Eye Requires Munitions - Part 1 | Find and turn in 3 boxes of 5.45 | V8 | XP, 7n40 barter | `6afeb32f8824b9ad3f4ee3f7` | Built | Built: hand in 3 FIR 5.45x39 ammo packs (any kind); unlocks a 5.45x39 7N40 offer at Voron LL2 (650 RUB each, 150 per restock) |
| V10 | Voron | The Eye Requires Munitions - Part 2 | find and turn in 3 boxes 7.62 | V9 | XP, 5.45 and 7.62 BP barter | `6afeb330ee909155fdd53269` | Built | Built: hand in 3 FIR 7.62 ammo packs (x39, x51 or x54R); unlocks 5.45x39 BP (750 RUB) and 7.62x39 BP (850 RUB) offers at Voron LL3, 150 per restock |
| V11 | Voron | The Eye Requires Munitions - Part 3 | Find and turn in 3 boxes of .338 | V10 | XP, .338 barters | `6afeb331ea2105fd5ee9ba17` | Built | Built: hand in 3 FIR .338 ammo packs; unlocks .338 FMJ (1600 RUB) and .338 AP (4500 RUB) offers at Voron LL4, 40 per restock |
| V12 | Voron | The Eye Never Forgets | Hunt down a rouge Priest and 2 Cultists | V11 | XP, Pyramid Head Funko | `6afeb332bfd2980faf94bee2` | Built | Built: kill a cultist Priest and 2 cultist warriors anywhere. The Pyramid Head Funko reward is skipped for now: it needs a new model |
| V13 | Voron | The Eye Requires Pickup - Part 1 | Pickup Sacrifice at Check 13 Marked room | V6 |  | `6b025b3ac405e51775492a6d` | Needs check | Built: find and hand in the Locked Case (Sacrifice); new spawn in the candle circle of the ground-floor cultist flat on Chekannaya 13 (Streets) |
| V14 | Voron | The Eye Requires Pickup - Part 2 | Pickup Sacrifice at woods sunken circle | V13 |  | `6b025b3c20b162caa2a98ec3` | Needs check | Built: find and hand in the Locked Case (Sacrifice); new spawn at the cultist circle in the sunken village on Woods (the same spot as `Q20_1`). My reading of "sunken circle"; it also needs a Sacrifice spawn there |
| V15 | Voron | The Eye Requires Pickup - Part 3 | Pickup Sacrifice at Lighthouse Marked room | V14 |  | `6afeb3347d7ffcad44de2494` | Built | Built: find and hand in the Locked Case (Sacrifice); its Lighthouse marked room spawn was already in place. |
| V16 | Voron | The Eye Requires Pickup - Part 4 | Pickup Sacrifice at Reserve Control room marked key | V15 |  | `6afeb335ba41467030270a07` | Built | Built: find and hand in the Locked Case (Sacrifice); its Reserve spawn was already in place |
| V17 | Voron | Reap The Wicked | Kill 20 PMCs with headshots | V16, V12 |  | `6afeb336c2c73fe5c7aa0b0e` | Built | Built: 20 PMC kills with headshots |
| V18 | Voron | Reap The Unfortunate | Kill 50 Scavs with Headshots | V17 |  | `6afeb3370d0cd9dc6356567d` | Built | Built: 50 Scav kills with headshots |
| V19 | Voron | Reap the Cursed | Kill tagilla and killa with headshots | V18 |  | `6afeb338d7f21a807d83dc9c` | Built | Built: kill Tagilla and Killa, each with a headshot |
| V20 | Voron | One Final Delivery | Pickup the Box from ground zero dead scientist and plant on shoreline in same raid | V19 |  | `6afeb33a2352ca9802efd929` | Needs check | Built: find the Final Sacrifice on Ground Zero, then plant it at new zone `V20` (covered boat in storage at the Shoreline pier). The Ground Zero spawn (at the dead scientist) used the Wrapped Package item; it now spawns the Final Sacrifice, as the sheet lists. "Same raid" can't be enforced: a transit chain runs GZ → Streets → Interchange → Customs → Shoreline, but the found item stays found across raids |

## Weiss (S)

| ID | Trader | Quest | Tasks | Unlocked by | Reward | Quest id | Status | Notes |
|---|---|---|---|---|---|---|---|---|
| S1 | Weiss | Real Life Wacka Mole | Eliminate 5 rouges (Braindead Scientists) | Q16 | XP 300k Roubles | `6a1346a78c34ba4a387ccf8f` | Built | Built: kill 5 Raiders in the Lab (my reading of "braindead scientists": Rogues don't spawn there); rewards XP and 300k RUB as designed. Starts when Q16 is done; Sheet: trd lvl .2 |
| S2 | Weiss | Please Place the Sharpie - Part 1 | Mark Radioactive Barrels in Labs | S1 | Xp, 2 Labs Cards | `6a13478c8c34ba4a387ccf97` | Built | Built: mark the radioactive barrels (existing zone `S2`); rewards 2 Labs keycards; Sheet: NO LOCALES |
| S3 | Weiss | Please Place the Sharpie - Part 2 | Mark Terragroup office Security Station by Security Armory | S2 | Xp, 100k roubles | `6a1348ae8c34ba4a387ccf9f` | Built | Built: mark the security station (existing zone `S3`); rewards 100k RUB as designed; Sheet: NO LOCALES |
| S4 | Weiss | Please Place the Sharpie - Part 3 | Mark Listening Post on Lighthouse in Upper Chalet | S3 | XP, M754, 3x-20x rifle scope | `6a13491a8c34ba4a387ccfa7` | Built | Built: mark the listening post (existing zone `S4`); rewards a Schmidt & Bender PM II 3-20x50 scope and a Remington M700 (default preset) in place of the design's "M754"; Sheet: NO LOCALES |
| S5 | Weiss | The Boogie Bomb - Part 1 | Find and Turn in 1 MCC | S1 | Xp, Labs Card, Res Unit Card | `6a1349bd8c34ba4a387ccfb0` | Built | Built: hand in 1 FIR Advanced current converter (MCC); rewards a Labs keycard and a Labs residential unit keycard; Sheet: NO LOCALES |
| S6 | Weiss | The Boogie Bomb - Part 2 | Find and Turn in 1 Moonshine | S5 | Xp, 1 GPU | `6a134bde8c34ba4a387ccfb7` | Built | Built: hand in 1 FIR moonshine; rewards 1 Graphics card; Sheet: NO LOCALES |
| S7 | Weiss | Smooth Brains - Part 1 | 5 Scav Kills on ground zero with Torrey Pines Logic T12W 30Hz thermal reflex sight | S1 | xp, 2 bottles of Vodka | `6a134dda8c34ba4a387ccfce` | Built | Built: 5 Scav kills on Ground Zero with a T12W fitted; rewards 2 vodka; Sheet: NO LOCALES |
| S8 | Weiss | Smooth Brains - Part 2 | 15 Scav Kills on Ground Zero with Torrey Pines Logic T12W 30Hz thermal reflex sight | S7 | Xp,REAPIR Assort | `6a134cf28c34ba4a387ccfc4` | Built | Built: 15 Scav kills on Ground Zero with a T12W fitted; unlocks a Trijicon REAP-IR offer at Weiss LL3 (250k RUB, my price); Sheet: NO LOCALES |
| S9 | Weiss | The Humane Society's After Us! | Start ground zero transit to streets then extract | S6 | Hidden Reward (Bottle of Water) | `6a134ffc8c34ba4a387ccfdd` | Built | Built: transit from Ground Zero to Streets, then survive and extract on Streets. Starts after S6. The bottle of water reward is hidden, as designed; Sheet: NO LOCALES |
| S10 | Weiss | It Must Be The Illuminati! | plant 2 cameras, Bridge overlooking main street on streets, Office overlooking courtyard at terragroup | S9 | Xp, Bag of croutons | `6a1351028c34ba4a387ccfec` | Needs check | Built: plant WI-FI Cameras at new zones `S10_1` (Nikitskaya sky-bridge over the main street) and `S10_2` (TerraGroup security office in the Cardinal); rewards a pack of rye croutons; Sheet: NO LOCALES |
| S11 | Weiss | Super Trooper | Find and Turn in Laundry Detergent and Painkillers x3 | S10 | xp, 1 trimidol, 3 etg, 2 zagustin | `6a1351948c34ba4a387ccff3` | Built | Built: hand in 1 FIR Ox bleach (the nearest thing to laundry detergent) and 3 FIR Analgin; rewards 1 Trimadol, 3 eTG-c, 2 Zagustin; Sheet: NO LOCALES |
| S12 | Weiss | Discombobulated - Part 1 | Find and turn in gyroscope 1 Labs By Robotic Arm | S11 | Xp, Roubles | `6a1352dc8c34ba4a387cd005` | Built | Built: find and hand in Gyroscope #1 (its Lab spawn by the robotic arm was already in place); Sheet: NO LOCALES |
| S13 | Weiss | Discombobulated - Part 2 | Find and turn in gyroscope 2 Labs Res Unit (Weiss Room) | S12 | Xp, Roubles | `6a13536a8c34ba4a387cd00c` | Built | Built: find and hand in Gyroscope #2 (its residential unit spawn was already in place); Sheet: NO LOCALES |
| S14 | Weiss | A Tasty Treat | Find Chemical on lighthouse Operating Room Key then transit to shoreline survive/extract with 1 pmc kill on shoreline | S10 | Xp, SIG Sauer ECHO1 1-2x30mm 30Hz thermal reflex scope assort | `6a1353b18c34ba4a387cd013` | Needs check | Built: find the Special Chemical on Lighthouse (spawn already in place), transit from Lighthouse, kill a PMC on Shoreline and survive that raid, hand in the chemical; unlocks a SIG ECHO1 offer at Weiss LL3 (180k RUB, my price); Sheet: NO LOCALES |
| S15 | Weiss | Side Effects | Kill 10 PMCS dialogue with JAR JAR BINKS MODE | S14 |  | `6a1355ac8c34ba4a387cd01f` | Built | Built: kill 10 PMCs. The text is in Jar Jar Binks mode, as designed; Sheet: NO LOCALES |
| S16 | Weiss | Take the fight to the Humane Society | Kill 2 rouges on Labs | S10 | XP, LIMP | `6a1355ee8c34ba4a387cd025` | Built | Built: kill 2 Raiders in the Lab (Rogues don't spawn there); rewards 1 L.I.M.P. plate; Sheet: NO LOCALES |
| S17 | Weiss | Illuminate the Illuminati | Kill Goons | S10 | Xp, LIMP | `6a1356e48c34ba4a387cd02d` | Built | Built: kill Knight, Big Pipe and Birdeye; rewards 1 L.I.M.P. plate; Sheet: NO LOCALES |
| S18 | Weiss | Brains Over Brawn | Go to labs and find documents Labs Manager Room | S13 | XP, 2 Labs Cards | `6a1357468c34ba4a387cd035` | Built | Built: find and hand in the TerraGroup shipment report (its manager's office spawn was already in place); rewards 2 Labs keycards; Sheet: NO LOCALES |
| S19 | Weiss | Brawn Over Brains | Kill 1 enemy will baton melee weapon | S18 | XP, Taiga melee(Hidden Reward) | `6a1359dd8c34ba4a387cd03e` | Built | Built: kill 1 enemy with the PR-Taran baton; hidden reward: a UVSR Taiga-1 machete; Sheet: NO LOCALES |
| S20 | Weiss | My Masterpiece | Get 10 kills with REAPIR scope | S19 | Xp, Thermal Goggles with assort unlock (Flea Ban?) | `6a135a8c8c34ba4a387cd048` | Built | Built: 10 kills with a REAP-IR fitted; rewards T-7 thermal goggles and unlocks a T-7 offer at Weiss LL4 (650k RUB, my price). The L.I.M.P. is now flea banned; the T-7 (a vanilla item) is not; Sheet: NO LOCALES |
| S21 | Weiss | Ultimate Body | Turn in damaged Cult Plates | S20 | Xp, 2 Custom Armor Plates(Assort Unlock with Flea Ban) | `6a135b598c34ba4a387cd050` | Built | Built: hand in 2 Cult Termite plates at 60% condition or less; rewards 2 L.I.M.P. plates and unlocks a L.I.M.P. offer at Weiss LL4 (180k RUB, my price). The L.I.M.P. is flea banned (`CanSellOnRagfair: false` in experimental_lightweight_limp.json); Sheet: NO LOCALES |

## In the repo but not in the sheet

| Trader | Quest | Quest id | Status | Notes |
|---|---|---|---|---|

## Custom quest items

| Item | Item id | Quest | In repo |
|---|---|---|---|
| R&D Files | `69b4d0c58cef59c5c553c4be` | Q6 | yes |
| Angel Stim |  |  | no |
| Labs Personel Files | `69b4d10f4891aa1c80b12b78` | Q15 | yes |
| Demon Stim |  |  | no |
| Signal Booster | `69b4d88a6b6e47c7c6093cc1` | Q16 | yes |
| Package | `69d2dbe0fd3c451b13480f2a` | X11 | yes |
| RedLedx | `69b4d15ea9ee50f56157c0cd` | Q18 | yes |
| Box of "legal" Chinese Peptides | `69b4f0e63266da01f06b0749` | Q19 | yes |
| The Briefcase | `69b4d251b8dba3688eda785f` | Q22 | yes |
| Secure Folder 0052 | `5938878586f7741b797c562f` | Q24 | no |
| Labrynth Photo Album Labrynth | `69b4d3bf669a409073138bb1` | Q26 | yes |
| Hidden Item | `69d2caf8c956d3a46db2e20e` | A8 | yes |
| 3 Folders | `69d2e75da92020043e7c085a` | A9_2 | yes |
|  | `69b4cb785480e8f6a36b20bc` | A9_1 | yes |
| Item In Heli | `69b4d5c725998b5696dcaf77` | A28 | yes |
| Lance of Longinus | `7ed1a943815a71a6cbec2de3` | A30 | yes (placeholder model) |
| Misato Bodypillow | `e8990a57a89c3744b68fd377` | A29 | yes (placeholder model) |
| QuestPackage Control Room | `69b4cdc223d83be3907d58d5` | X10 | yes |
| Questpackage Streets | `69afb77d9bd526e56c0c34d7` | X20 | yes |
| Drive At Heli Lighthouse | `69b4cd55c28d7079a2e4372e` | C3 | yes |
| Package on Interchange | `69b4ccf02212c2e699d6652d` | P8 | yes |
| Gyroscope 1 Labs | `69b4eeaf8e3cf3d70d820d11` | S11 | yes |
| GyroScope 2 Labs | `69b4eef739f0077489484909` | S12 | yes |
| Chemical Lighthouse | `69b4efd4696fcee5c85250a4` | S14 | yes |
| Documents Labs | `69b4f058d7f63d42ceed6c9b` | S18 | yes |
| Custom Plates(Reward) | `69d44b9ec379dcfd2bf8de40` | S20 | yes |
| Diary on reserver heli | `69bb4430d567f0f75c4c02f6` | C3 | no |
| Sacrifice | `69d1f5c5d8786ae5cfe6c66d` | V13-V16 | yes |
| Final Sacrifice | `69d2cd74c9543f516911c29d` | V20 | yes |
| Injectors Case Shipment | `69bb46282a87c0f36004a252` | N13 | no |
| Find Rap Sheet | `69d2ca6e6c1d42de861b9745` | N15 | yes |
| Faulty Gunpowder | `6b025ad0d88a2ca09c553824` | X6 | yes |
| Bowling Ball | `197e9de8b31ba47ef2b7b6a1` | P16 | yes |
