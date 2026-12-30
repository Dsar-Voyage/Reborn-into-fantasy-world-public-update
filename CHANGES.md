# Release notes

Each published update lists the sections and entries it changed, so you can copy only those into your save or remix
(see the [README](README.md) and the [UPDATE_GUIDE](UPDATE_GUIDE.md) for how). The machine-generated list for every
release is in [`releases/`](releases/).

**This world is part of our maintenance program:** comments, requests and feedback are addressed much faster, and every
fix that ships gets an entry here.

---

## 12.30 — Watch Your Swing (published 2026-12-30, publish 16)

🎯 Attacks on unnamed monsters no longer cost a bystander their life, and loot counts add only what you just picked up. **Two changed and three new entries; nothing else moved.**

### 🛡️ 1. Stray hits on bystanders
- AI instruction `generateActionInfo`: a new rule says who is hit. An attack on a monster hits that monster, not a named character nearby.
- New trigger `stray_blow_guard` (stored under the id `LKuOwPhN`): if such an attack still hurts one of the world's own characters whose name isn't in the action, their health is set back in the same turn, before the story is written.
- New trigger `stray_blow_guard_bonds` (id `ZJ840yZ9`): puts back relationship losses from that hit by the end of the next turn. Copy it together with `stray_blow_guard`.
- Attacks that name a character still count.
- 🧪 Three stray hits came up on their own in testing with the guard; all three characters were healed the same turn.

### 💎 2. Core and loot counts
- AI instruction `ItemGenerationAndUsage`: only what was gained this turn is added, never a running total from the story.
- New trigger `loot_count_note` (id `aCqAWiqp`): on hunting turns the story gives the newly collected number instead of a total.
- 🧪 In the last test round, core numbers matched in all three games.

Both AI instructions sit close to the 20,000 character limit, so some other sentences in them were shortened to make room.

### 🧾 Known issues
- When a stray hit is undone, the combat card still shows the hit and a "recovers" line.
- Damage a monster does to a bystander on that same turn can be undone too.
- Monsters that get a name during play aren't protected.
- Characters may still say a total out loud, and a core is sometimes added while the story still has it on the ground.

---

## 12.29 — Fairs, Ghosts and Flying Mud (published 2026-12-29, publish 15)

🛡️ Iron Stance no longer stops thrown things, and the world gains 13 random scenes, 6 festivals and 10 Divine Realm events.

> **Read this before copying from the machine list.** It shows about 4,100 modified entries because Voyage moved its save format again (v39.24): names and descriptions of abilities, traits, triggers and quest triggers moved into their own Name and Description fields, trait items and resistances moved into StartingItems and DamageAffinities, and image links were shortened. Their content is unchanged. **The real changes are the 14 new and 13 changed entries below.**

### 🛡️ 1. Iron Stance
- Ability `Iron Stance` and trait `Swordsman`: the guard turns melee blows only. Arrows, bolts, spells, breath and anything thrown land as if no guard were set.
- New trigger `iron_stance_melee_only` (stored under the id `uFeSSAtS`) reminds the narrator of the rule on the turn it matters, and keeps characters from explaining it aloud.
- 🧪 In the last test round, three games threw things at a swordsman in Iron Stance: the blade stopped none of six throws, and melee blows were still turned in all three.

### 🎲 2. Thirteen random scenes (31 in total)
New narrative events: `reNShift`, `reGhosts`, `reRiddle` (dungeons), `reFlourB`, `reFunerl` (ships), `reTrollB`, `reStoneS`, `reQuietV`, `reLateCa` (the wild), `reGraveN`, `reDiscip` (towns), `reSameNo`, `reNotYet` (Divine Realm). They need the changed triggers in section 3 to appear.

### 🎪 3. Festivals, Divine Realm events and invented places
- Six festivals (14 in total): the Turning Back, the Moon Run, the Academy Festival, the Wassail, the Night of Masks and the Goddess's Rest. New games start at a random point in the festival calendar; existing saves keep theirs.
- Ten small Divine Realm events (130 random events in the whole world).
- A place the story invents counts as town or wild based on where the party came from.
- Changed triggers; copy them together: `re_dispatcher`, `route_aurelis_to_haverly`, `route_haverly_to_aurelis`, `route_haverly_to_menmura`, `route_menmura_to_haverly`, `route_menmura_to_gatehold`, `route_gatehold_to_menmura`, `route_demon_castle_to_port_noctara`, `route_port_noctara_to_demon_castle`.
- Quest `A Toast for the Wrong Tree` and trigger `q04_cidermere_wassail` no longer say that the Wassail is nine days away.

### 🧾 Known issues
- The narrator can sometimes speak or make a small promise for your character.
- Very rarely, the narrator prints some of its own notes for one turn.

---

## 12.18 — Creature Portraits (published 2026-12-18, publish 14)

🐉 Monster characters' portraits no longer carry a human age or sex, and the world moved to Voyage's v39.14 format.

### 🖼️ 1. Creature portraits
- 🐲 A Race with no human torso (dragon, slime, living armor) is described by its animal life stage ("a young dragon"), never years, and with no sex in the description or the Preserve line. Both the opening-line rule and the final checklist of the portrait instructions now carry this exception.
- 📏 A few sentences elsewhere in the same instructions were tightened, without changing what they say, to stay under Voyage's 20,000-character limit per AI task.
- 🧪 Tested three times with a custom young dragon: every portrait made from the prompt was a four-legged dragon with no clothing, its scarf around the neck and the whole body in frame.
- 💡 Press Generate on the Backstory step first; the two free portraits the creator shows before that are Voyage's own and may not match your character.

### ⚙️ 2. Voyage v39.14 format
Voyage moved worlds to compatibilityRevision 14: names and descriptions of story starts, quests, game modes and NPC types now live in Name and Description components, story-start items in StartingItems and NPC-type resistances in DamageAffinities. That is why 100 story starts, 499 quests, 21 game modes and 95 NPC types show as modified: their content is unchanged. The only content change is `generateCharacterBackground`.

### 📝 3. World page
The description's trigger count now reads 696 (230 scripted), and the presentation line mentions creature portraits.

---

## 12.16 — Rules You Can Feel (published 2026-12-16, publish 13)

⚔️ Nine of the most-picked traits now have real rules you can play against, monster characters get real monster portraits, and the world moved to Voyage engine v39.

### 🧬 1. Traits with real rules
Human, Reincarnated as a Monster, Swordsman, Mage, Appraisal Eye, Item Box, Dragon Hatchling, Fire Affinity and Mana Allergy now spell out how they work in play: what they cost (Minor, Moderate, Heavy or Extreme stamina, mana or health), what they can't do, how they grow (skill ladders with techniques at fixed values), how they fail, what counters them and how the world reacts to them. At 0 stamina you're winded; at 0 mana you're dizzy and can't cast.
- 🧑 **Human:** Human Adaptability, once per scene: shake off poison, fear or charm, or retry a non-combat check you just failed (not a missed attack).
- 👾 **Reincarnated as a Monster:** your status screen shows your monster race; the world treats a talking monster as a monster first; evolution runs at levels 10, 20 (you name the path) and 30.
- ⚔️ **Swordsman:** Blade Flash and Iron Stance cost stamina, and a winded swordsman has no techniques until rested. Iron Stance turns melee blows, not arrows, thrown weapons or spells.
- 🔮 **Mage:** spells are chanted aloud until Silent Incantation (20) and cost mana; a spell below 0 mana fizzles. Mana Potions restore 30.
- 👁️ **Appraisal Eye:** an item glance is free; reading a person costs a little mana and the turn, and they feel it. Nobles take an unasked reading as a grave insult.
- 📦 **Item Box:** costs nothing, holds a cart's worth, nothing alive, can't be reached into mid-dodge; Anti-Magic Field locks it.
- 🐉 **Dragon Hatchling:** no hands and no real flight yet; the breath is a warm puff (real fire comes with evolution); Hatchling Roar sends small creatures running. Furnace path or hoard path at level 20.
- 🔥 **Fire Affinity:** Fireball and Flame Wall (needs spellcasting 10); fire spreads indoors; weak to ice.
- 🤧 **Mana Allergy:** -10 spellcasting and wrong-colored spells, but curses slide off you.
- 🔧 The Appraise ability text matches the new costs.

### 🖼️ 2. Monster portraits stay monsters
- 🐉 A dragon, slime or living armor is drawn as that creature: whole, on all fours, with no human torso, arms, hands or clothing, whatever the build, age, job or outfit picks. Accessories sit on a horn, the neck or the tail. Applies when you press Generate on the Backstory step of the character creator. 🙏 Thanks to Luma_Shadeweaver for reporting it.

### ⚙️ 3. Voyage engine v39
- 🔧 The world moved to Voyage's v39 format with every map position, path, faction and lore entry intact.
- 📝 **For anyone diffing by hand:** the format change marks every place, faction, lore, skill, resource and narrative-event entry as modified in this release. Only their storage layout changed; their text didn't. The real content changes are in `traits` (35 entries), `abilities` (Appraise) and `aiInstructions` (character portrait instructions).

---

## 12.11 — The Big Polish (published 2026-12-11, publish 12)

📬 Our first update since October, built from your /feedback reports and comments. 🛠️ **This world is now part of our maintenance program:** comments, requests and feedback are read and fixed much faster. The world now runs on Voyage's new engine, every NPC, town and region got a writing pass, NPCs feel more like people, and two new map pins make getting around easier.

### ⚙️ 1. Running on Voyage's new engine
- 🔧 **Everything moved to engine v38.** Status screens, all 17 cheat skills, the gacha pity counter, monster evolution, crafting and gathering, the Academy party room and the Undying Holy Mark all keep working on the new engine.
- 🧹 **Cleaner saves.** Old runtime leftovers were cleared out of the world file.

### 🗺️ 2. Getting around
- ⛩️ **Gate to the Other World:** a new pin on the Divine Realm map takes you straight to the Hajimari Village Shrine.
- 🙏 **Shrine of Divine Invitation:** a new pin above Hajimari takes you back to the Goddess's Office waiting room. No new cheats or pulls, just a quicker way back.
- 🚪 **"Step through the gate" just works.** Say it plainly and you arrive at Hajimari; name Aurelis or the Grand Cathedral and you arrive there instead.
- 🧭 **No more surprise teleports.** Asking for the mess hall, the guest wing and 13 other common rooms could send you to a fort or villa on the other side of the map. Those rooms now carry their own place's name (Greywatch Mess Hall, Duskwater Guest Wing ...).

### ⚔️ 3. Combat and rewards
- 🏹 **Pinning and capturing abilities never kill.** Pinning Volley could be narrated as a 420-damage finisher. It now does what it says: light damage, and the target is stuck in place.
- 🩸 **Beaten named foes stay down.** A named enemy at Near Death no longer wanders off the scene before the fight is resolved, so you get your win and your XP.
- 🛡️ **Perfect Parry Counter fires more often.** It now needs a B-rank success instead of an A-rank.
- 🎁 **Rewards match what you actually got.** The narrator no longer prints its own item cards, stats, Gold amounts or titles. Only what the game really granted shows up.

### 💬 4. NPCs feel more like people
- 🫂 **Social life comes from the story.** NPC behavior was split: the AI's planned NPC moves now cover fights and danger only, and everyday behavior comes from each NPC's own record and the narrator. Conversations flow more naturally.
- 🤫 **Your name stays yours.** NPCs don't use your name until you've told them.
- 🔁 **Fewer repeated lines.** NPCs are told to drop a joke, nickname, offer or warning once it's been used, and a quiet moment (eating, resting, listening) no longer gets a job pitch. Some repetition is still there; we're watching it.
- 💰 **No sale without your say.** Naming a price or a counteroffer isn't a purchase, and your character's speech doesn't gain promises or deals you didn't make.
- 🎣 **Room to breathe.** A new quest hook doesn't pile onto an open quest unless you go looking for work.

### ✍️ 5. Writing pass
- 📖 All 271 NPCs, 226 locations, every area and all 46 regions got a polish pass: clearer, more vivid, same facts.
- 🧠 Story summaries keep the personal things people tell you instead of squeezing them out.

### 🧪 6. Experimental: update the game you're already playing
- 💾 **The Voyage Save Updater** (<https://dsar-voyage.github.io/Voyage-save-updater/>) is getting support for this world. It brings a new release into a game you've already started and keeps your character, story, party and progress. It runs in your browser and never uploads your save.
- 🛟 **It's experimental, with no guarantee.** Make a backup first (Settings → Game → Save a Copy) and keep playing the copy if anything looks wrong. You need a computer (saves are too big to paste on a phone); the walkthrough on the page takes you through every step.
- 🎨 Some things still need a new game: new openings and story moments you've already passed.

### 🐛 Known issues
- 🔁 NPCs can still fall into a favorite nickname or bit over a long scene. Tell us with /feedback when it happens.
- 🕳️ The small cave hole that leads back outside still does. The deeper passage would need a new area, and the map is full.

🙏 Thanks to everyone who sent /feedback and comments. **This world is now part of our maintenance program**: reports are read and fixed much faster, and every update is published with its full change list at https://github.com/Dsar-Voyage/Reborn-into-fantasy-world-public-update

Changed sections and entries: [releases/12.11.changes.md](releases/12.11.changes.md).

---

## 10.23 — Real shopping, Church healing and better travel (published 2026-10-23, publish 11)

The baseline of this repository: the world as published on 2026-10-23. Every file is new in this release, so there is
no change list to copy from; start a new game, or use the whole release.

### 🧪 Potion counter
- Anywhere in Aurelis, say you buy a healing potion. With 10 Gold, the coin leaves your bag and a Low Healing Potion lands in it, right on your inventory screen.
- Short on Gold? No sale, and no IOUs.

### ⛪ Church healing
- Companion down? Take them to the Grand Cathedral in Aurelis or the Village Shrine in Hajimari and ask the priest for help.
- For 30 Gold, the fallen companion is back on their feet, and only them.
- Can't pay? The priest still keeps them stable for free.

### 🧭 Rooms with their own names
- Six rooms shared a name with a room somewhere else, so asking for one could send you across the map. Each now has a name of its own: Wyvern Lamp Room, Snowcap Harpy Ledges, Chalkmilk Kraken Nursery, Tuskhand Grievance Hall, Dolphin Lamp Gallery and Kelpwood Spawn Beds.

### 🔧 Fixed
- Ferry, coach and teleport fares are charged properly on a quick return trip.
- A long-running mystery keeps its secrets even if you walk away from one of its scenes partway through.
