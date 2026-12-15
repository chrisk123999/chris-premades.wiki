[Generics](../wiki/Generics) / Summon Modifier

# Summon Modifier

Adds an effect, items, hit points per hit die or the magical property on damaging items to summons as they are created. Only summons that
match the source and creature type filters are changed.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `summonModifier` | item | `actorPreCreate` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Identifiers**<br>`sourceIdentifiers` | Select Identifiers |  | Only modify summons created by items with these identifiers. Leave empty for any summon. |
| **Source Item Types**<br>`sourceItemTypes` | Choices |  | Only modify summons created by items of these types. Leave empty for any item type. |
| **Spell Schools**<br>`spellSchools` | Choices |  | Only modify summons created by spells of these schools. Leave empty for any school. |
| **Creature Types**<br>`creatureTypes` | Choices |  | Only modify summons of these creature types. Leave empty for any creature type. |
| **Effect**<br>`effect` | Select Effect |  | Effect from this item to add to the summon. |
| **Items**<br>`items` | Documents |  | Items added to the summon. |
| **Use Owner Formulas**<br>`ownerFormulas` | On/Off | Off | Resolve the added items' healing and damage formulas against this item's owner. |
| **Hit Points per Hit Die**<br>`hpPerHitDie` | Number | `0` | Hit points added to the summon's maximum for each of its hit dice. |
| **Temporary Hit Points**<br>`tempHp` | Formula | `0` | Temporary hit points the summon starts with. |
| **Magical**<br>`magicalWeapons` | On/Off | Off | The summon's natural weapons gain the magical property. |
| **Prompt to Use**<br>`confirm` | On/Off | Off | Prompt the owner before the summon is modified. |

## Used by

<details><summary>6 CPR items</summary>

[Durable Summons (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Durable_Summons_Qq2nrHA3SwFGHMsF.json), [Explosive Cannon (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Explosive_Cannon_uqU8vEAuZTJfAo62.json), [Fortified Position (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Fortified_Position_axpFHg0S9YjjZB1i.json), [Guardian Spirit (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Guardian_Spirit_KWDIaAIZDtfajzUt.json), [Mage Hand Legerdemain (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Mage_Hand_Legerdemain_eLCfFvRANpNd6kGv.json), [Mighty Summoner (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Mighty_Summoner_4UMXYEVAr9NJHG2R.json)

</details>
