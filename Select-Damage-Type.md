[Generics](../wiki/Generics) / Select Damage Type

# Select Damage Type

Prompts for a damage type and applies it to every damage roll of the item. No prompt is shown when fewer than two types
are available. When a damage part has several types, the system's damage dialog is skipped so only this prompt asks.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `selectDamageType` | item | `itemPreambleComplete`, `itemDamageRoll` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Damage Type**<br>`damageType` | Choices |  | Prompt for a damage type when this item is rolled. |
| **Remember Choice**<br>`rememberChoice` | On/Off | Off | Offer "Don't ask again this combat" on the damage type prompt. |
| **Choose When Cast**<br>`atCast` | On/Off | Off | Prompt once when the spell is cast and use that damage type for every later damage roll. |

## Used by

<details><summary>5 CPR items</summary>

[Breath Weapon (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Breath_Weapon_MUGyGdVlz4BkKKp9.json), [Chromatic Orb (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Chromatic_Orb_ikmfjwYJLw1uEQlo.json), [Elemental Rebuke (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Rebuke_elementalRebuke1.json), [Spirit Guardians (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Spirit_Guardians_1Z3tR4yDPjQDHxbM.json), [Terrorizing Force (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Terrorizing_Force_hKX6vyT5XlMIOXAE.json)

</details>
