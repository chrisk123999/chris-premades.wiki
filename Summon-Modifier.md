[Generics](../wiki/Generics) / Summon Modifier

# Summon Modifier

Adds an effect, items or the magical property on damaging items to summons as they are created. Only summons that
match the source and creature type filters are changed.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `summonModifier` | item | `actorPreCreate` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Identifiers**<br>`sourceIdentifiers` | Select Identifiers |  | Only modify summons created by items with these identifiers. Leave empty for any summon. |
| **Creature Types**<br>`creatureTypes` | Choices |  | Only modify summons of these creature types. Leave empty for any creature type. |
| **Effect**<br>`effect` | Select Effect |  | Effect from this item to add to the summon. |
| **Items**<br>`items` | Documents |  | Items added to the summon. |
| **Magical**<br>`magicalWeapons` | On/Off | Off | The summon's items that deal damage gain the magical property. |
| **Prompt to Use**<br>`confirm` | On/Off | Off | Prompt the owner before the summon is modified. |

## Used by

<details><summary>3 CPR items</summary>

[Explosive Cannon (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Explosive_Cannon_uqU8vEAuZTJfAo62.json), [Fortified Position (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Fortified_Position_axpFHg0S9YjjZB1i.json), [Mage Hand Legerdemain (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Mage_Hand_Legerdemain_eLCfFvRANpNd6kGv.json)

</details>
