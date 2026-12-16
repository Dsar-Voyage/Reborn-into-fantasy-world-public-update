# Sections (12.16)

Every section of the world, as one file in [`sections/`](sections/). The big sections are also split
into one file per entry in [`entries/`](entries/). **content** and **settings** sections are safe to
copy into your own save; leave **meta** sections alone.

| Section | Category | What it holds | Size | Entries | Changed in 12.16 |
|---|---|---|---|---|---|
| [abilities](sections/abilities.json) · [entries](entries/abilities/INDEX.md) | content | Every technique and ability (affinities, magic, combat), with unlock levels and effects | 1,261,339 B | 1425 | **yes** |
| [aiInstructions](sections/aiInstructions.json) · [entries](entries/aiInstructions/INDEX.md) | settings | Narrator and engine instruction blocks (story, NPCs, encounters, starts) | 355,177 B | 18 | **yes** |
| [areas](sections/areas.json) · [entries](entries/areas/INDEX.md) | content | Every area inside a location (v38 keeps areas as their own records) | 1,553,288 B | 1098 | **yes** |
| [attributeSettings](sections/attributeSettings.json) | settings | Attributes and their modifiers | 1,082 B |  | no |
| [authorSeeds](sections/authorSeeds.json) | content | Writing-style seeds for the narrator | 14,271 B |  | no |
| [characterArchetypes](sections/characterArchetypes.json) · [entries](entries/characterArchetypes/INDEX.md) | content | Templates for generated characters | 31,361 B | 63 | no |
| [characterCreationMusic](sections/characterCreationMusic.json) | settings | Music used during character creation | 10 B |  | no |
| [characterCreationSettings](sections/characterCreationSettings.json) | settings | Character creator steps and options | 74 B |  | no |
| [combatSettings](sections/combatSettings.json) | settings | Damage types and combat rules | 1,519 B |  | no |
| [compatibilityRevision](sections/compatibilityRevision.json) | meta | Voyage layout revision | 2 B |  | **yes** |
| [death](sections/death.json) | settings | What happens when a character goes down | 3,812 B |  | no |
| [encounterElements](sections/encounterElements.json) · [entries](entries/encounterElements/INDEX.md) | content | Building blocks for generated encounters | 29,346 B | 88 | no |
| [endGame](sections/endGame.json) | settings | Ending narration | 1,354 B |  | no |
| [factions](sections/factions.json) · [entries](entries/factions/INDEX.md) | content | The six Houses, minor Houses, academies, guilds and other groups | 103,643 B | 26 | **yes** |
| [gameModes](sections/gameModes.json) · [entries](entries/gameModes/INDEX.md) | content | Play modes and their narrator rules | 104,276 B | 21 | no |
| [gameplayMusicSettings](sections/gameplayMusicSettings.json) | settings | Gameplay music | 12,503 B |  | no |
| [heroesVersion](sections/heroesVersion.json) | meta | World schema version | 3 B |  | **yes** |
| [imageModelSource](sections/imageModelSource.json) | settings | Image model choice | 20 B |  | no |
| [imagePromptConfiguration](sections/imagePromptConfiguration.json) | settings | Image prompt routing for portraits and scenes | 14,451 B |  | no |
| [itemSettings](sections/itemSettings.json) | settings | Item categories, tiers and slots | 3,928 B |  | no |
| [itemTypes](sections/itemTypes.json) · [entries](entries/itemTypes/INDEX.md) | content | Every item: weapons, armor, tools, clothing, food, Credits | 381,701 B | 464 | no |
| [locationArchetypes](sections/locationArchetypes.json) · [entries](entries/locationArchetypes/INDEX.md) | content | Templates for generated locations | 21,749 B | 40 | no |
| [locationSettings](sections/locationSettings.json) | settings | Location rules | 262 B |  | no |
| [locations](sections/locations.json) · [entries](entries/locations/INDEX.md) | content | Every place, its areas, pictures and hidden info | 1,185,293 B | 228 | **yes** |
| [mods](sections/mods.json) | meta | Installed mods | 60 B |  | no |
| [nameFilterSettings](sections/nameFilterSettings.json) | settings | Name filter rules | 42,546 B |  | no |
| [narrativeEvents](sections/narrativeEvents.json) · [entries](entries/narrativeEvents/INDEX.md) | content | Timeline events and side events | 63,485 B | 31 | **yes** |
| [narratorStyle](sections/narratorStyle.json) | settings | Narrator voice | 1,886 B |  | no |
| [npcTypes](sections/npcTypes.json) · [entries](entries/npcTypes/INDEX.md) | content | Types used for generated NPCs | 410,583 B | 95 | no |
| [npcs](sections/npcs.json) · [entries](entries/npcs/INDEX.md) | content | Every named character: profiles, looks and hidden info | 2,145,586 B | 271 | no |
| [objectives](sections/objectives.json) · [entries](entries/objectives/INDEX.md) | content | Quest objectives (each quest's steps) | 365,134 B | 2011 | no |
| [otherSettings](sections/otherSettings.json) | settings | Miscellaneous numbers | 119 B |  | no |
| [premadeCharacters](sections/premadeCharacters.json) · [entries](entries/premadeCharacters/INDEX.md) | content | The premade player characters | 167,282 B | 72 | no |
| [progressionSettings](sections/progressionSettings.json) | settings | Levelling cadence | 4,126 B |  | no |
| [questTriggers](sections/questTriggers.json) · [entries](entries/questTriggers/INDEX.md) | content | Quest progress triggers | 424,478 B | 499 | no |
| [quests](sections/quests.json) · [entries](entries/quests/INDEX.md) | content | Every quest | 1,168,998 B | 499 | no |
| [randomNames](sections/randomNames.json) | content | Random name pools | 12,057 B |  | no |
| [realms](sections/realms.json) · [entries](entries/realms/INDEX.md) | content | The realms (the mortal world and the Divine Realm) | 4,768 B | 2 | **yes** |
| [regionArchetypes](sections/regionArchetypes.json) · [entries](entries/regionArchetypes/INDEX.md) | content | Templates for generated regions | 22,445 B | 34 | no |
| [regions](sections/regions.json) · [entries](entries/regions/INDEX.md) | content | Map regions | 227,831 B | 46 | **yes** |
| [relationshipStages](sections/relationshipStages.json) | settings | Relationship stages | 869 B |  | no |
| [resources](sections/resources.json) · [entries](entries/resources/INDEX.md) | settings | Health, Stamina and the species resources | 5,779 B | 3 | **yes** |
| [skillSettings](sections/skillSettings.json) | settings | Skill rules | 622 B |  | no |
| [skills](sections/skills.json) · [entries](entries/skills/INDEX.md) | content | Every skill | 116,805 B | 97 | **yes** |
| [storySettings](sections/storySettings.json) | settings | Story settings | 9,664 B |  | no |
| [storyStarts](sections/storyStarts.json) · [entries](entries/storyStarts/INDEX.md) | content | Every story start | 690,099 B | 100 | no |
| [successLevelSettings](sections/successLevelSettings.json) | settings | Success level narration | 7,481 B |  | no |
| [tipSettings](sections/tipSettings.json) | settings | Loading tips | 22,688 B |  | no |
| [traitCategories](sections/traitCategories.json) · [entries](entries/traitCategories/INDEX.md) | content | Trait categories (species, backgrounds, affinities ...) | 130,049 B | 17 | **yes** |
| [traits](sections/traits.json) · [entries](entries/traits/INDEX.md) | content | Every trait: species, Houses, affinities, backgrounds and their narrator rules | 2,355,382 B | 1512 | **yes** |
| [triggerDefinitions](sections/triggerDefinitions.json) · [entries](entries/triggerDefinitions/INDEX.md) | content | Every trigger: the clock, events, combat, homes, portrait looks ... | 1,350,132 B | 696 | no |
| [worldLore](sections/worldLore.json) · [entries](entries/worldLore/INDEX.md) | content | World lore entries | 1,077,856 B | 349 | **yes** |
