# Playtest fixes (temporary)

Working list from the 2026-12-18 playtest notes. Delete this file once everything is done or moved into `QUESTS.md`.

## Done

Not committed yet. Only text changed unless the line says otherwise.

**Text**
- [x] Currency of War: "Of" lowercased in the name, and "Wouldnt't" → "Wouldn't".
- [x] Born to Shit, Forced to Wipe: "So we're", "'Nam".
- [x] Meet God?: "pass some my way *wink*".
- [x] Xiaoming, Silk Road's success text: "The first step in our ten-thousand-year-plan."
- [x] Poor Man's Propital: renamed from "Poor Mans Propitol".
- [x] Soylent Green: "Use an eTG stimulant in raid".
- [x] Triple Gem - Part 1: "Sanitar, Killa, or any of the Goons".
- [x] Ok Boomer - Part 3: "Kill a PMC".
- [x] The Auto Price - Part 2: "Reach level 3 loyalty with Price". The quest always checked for LL3. The text was the problem.
- [x] Loyalty wording matches vanilla ("Reach level N loyalty with X") in Domain Expansion and The Sun Never Sets - Part 1 too.
- [x] Transfer Student: skill steps use vanilla's wording, "Reach the required Attention skill level". The game shows the target level in the progress bar. Training Arc changed to match.
- [x] Light Reading: "Find any 3 books in raid" in place of the list of six book names.
- [x] The Eye Requires Munitions 1–3: "Find 5.45x39 / 7.62 / .338 Lapua Magnum ammo packs in raid" in place of the full ammo lists.

**Found-in-raid wording.** The rule: the find step says "in raid"; the hand-over step is "Hand over <item>", with no "found in raid" (the game already marks it).
- [x] Much Needed Shipment: "Hand over Injector case".
- [x] English Opening - Part 3: "Hand over one of Tagilla's welding masks".
- [x] Live, Laugh, Love - Part 2: "FIR Screws" / "FIR Bolt" → the item names, "Pack of screws" / "Bolts".
- [x] Live, Laugh, Love - Part 3: "FIR Blue folders" → the item name; the converter find step gained "in raid".
- [x] The Eye Requires Bliss: "Hand over Analgin painkillers".
- [x] The Eye Requires Munitions 1–3, Light Reading: "found in raid" removed.
- [x] Same rule applied to: Stocking Up (vodka), I Can't Aim (LEDX), Ammo Lover and Molecular Assembly - Part 2 (find steps gained "in raid").

**Conditions**
- [x] Objectives no longer hidden: Priced Out (Scav kills), Chain of Custody - Part 2 (Scav kills), The Pie? It's Far Too Hot, Glory to CCP - Part 2, Frequent Flier, Meet Your Maker.
- [x] Domain Expansion: the Weiss LL2 condition is removed. It now needs LL2 with Chimera, Price, Xiaoming, Needle and Atlas.

**Checked, no change**
- [x] Concussion Tested: the kill counter really does need you to survive the raid (`ExitStatus: Survived`), so "and survive the raid" is right. Kills only count in raids you survive.

## Needs you

**Assort unlocks: where should each go?**
- [ ] Welcome Back: VOG-25 is strange this early.
- [ ] Getting Connected: Khorovod armband is useless this early. Move it, or swap it for something else?
- [ ] I Can't Aim: PBP should come well after the 9x19 AP 6.3 unlock.
- [ ] Check Please: DevTac Ronin is a little early.
- [ ] Poppin' a Proppie: 9x21 BT, keep or move?

**Pacing**
- [ ] Release the Storyteller batches earlier. Today: 9 lines open at Domain Expansion, 9 more need Offering to the Eye (Q20), 11 more need Daedalus' Curse (Q25), Ace's Legacy needs Epilogue.
- [ ] The long gap between finishing the other traders, starting Voron, and the last Storyteller wave.

**Your writing** (I can draft `[PH]` text if you want)
- [ ] Rewrite the descriptions: Eastern Medicine, Triple Gem, The Pie? It's Far Too Hot.
- [ ] The Eye Looks Back: description is too vague.

**Other**
- [ ] Quest images: This Cranker is Crazy and Reap the Unfortunate (both use `64a2c8e0e4c3b3082302e5bd.jpg`). Icons are in `SPT_Data/images/quest/icon` of the test install.
- [ ] Awkward Assembly 1–3: these already use `WeaponAssembly`, the vanilla Gunsmith objective, which takes the gun on hand-in. What should change?
- [ ] Visibility audit: decide which of the hidden objectives below to keep.

## Check in game

- [ ] With objectives no longer hidden, steps can now finish out of order. Check these still make sense:
  - Glory to CCP - Part 2: "Survive and extract from the location" could finish before the package is found.
  - Meet Your Maker: the transit and vehicle extract could finish before the roofs are checked or the case is found.
- [ ] Domain Expansion: completes at LL2 with the five traders, without Weiss.
- [ ] Renamed quests show their new names: Currency of War, Poor Man's Propital.
- [ ] The Humane Society's After Us! and Brawn Over Brains show an unknown reward before completion, and still give the item.

## Hidden rewards

Two rewards marked hidden in the design weren't hidden in game. They used `"isHidden": true`, which neither the game's quest screen nor the SPT server reads. Both now use `"unknown": true`, as vanilla does, which shows a placeholder until the quest is done.
- [x] The Humane Society's After Us!: Bottle of water.
- [x] Brawn Over Brains: UVSR Taiga-1 machete.

Already using `"unknown": true`: Collector, Back 2 Bazics, Back To The Future, Loot Lord - Part 2 and Part 4, Into The Maze, The Eye Looks Back, and Daedalus' Curse's assort unlock.

## Visibility audit

Checked every RTT2 quest (all 318, Fence included) for the other ways an objective can be hidden or unclear: objectives nested under another (`parentId`), counters hidden by a huge `value`, secret quests, and objectives with missing or empty text. None found. Refusal and Acceptance have fail conditions without text, as most vanilla quests with that kind of fail condition do.

Objectives still hidden until another step is done (15 quests). Most are "survive and extract" after the main step, which is how vanilla does it.

| Quest | Hidden step | Waits for |
| --- | --- | --- |
| The Crying of Lot 49 | Mark the 4 graffiti on Customs | Kill Reshala |
| The Crying of Lot 49 | Plant the gold chain at Sanitar's house; kill Sanitar | Survive and extract from Customs |
| Flat Life Regen - Part 3 | Survive and extract | 10 minutes of heavy bleed |
| Safe on Block - Part 3 | Survive and extract | 10 minutes with no food or water |
| Priced In | Survive and extract from Streets | All 3 dollar stacks |
| New Money | Survive and extract from Streets | The bitcoin at the ATM |
| Glory to CCP - Part 1 | Survive and extract | Find the apartment |
| Delay, Deny, Defend | Plant the gunpowder | Find the gunpowder |
| Marathon Dose - Part 1 | Each transit and the extract | The step before |
| Marathon Dose - Part 2 | Each transit and the extract | The step before |
| Marathon Dose - Part 3 | Each transit and the extract | The step before |
| Soundcloud Soliloquy | Find the Rap Journal | Search the toy and book store |
| Paramilitary Pasta | Leave the purified water | Find the spaghetti corner |
| The Humane Society's After Us! | Survive and extract from Streets | Transit from Ground Zero |
| A Tasty Treat | Transit, then the PMC kill | The step before |
| One Final Delivery | Leave the Final Sacrifice | Find it on Ground Zero |
