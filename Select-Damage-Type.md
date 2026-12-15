[Generics](../wiki/Generics) / Select Damage Type

# Select Damage Type

Prompts for a damage type and applies it to every damage roll of the item. No prompt is shown when fewer than two types
are available. When a damage part has several types, the system's damage dialog is skipped so only this prompt asks.
On an effect, it converts the base damage type of the actor's matching items instead: a single type applies without a
prompt.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `selectDamageType` | effect, item | `itemPreambleComplete`, `itemDamageRoll`, `actorDamageRoll` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Damage Type**<br>`damageType` | Choices |  | Prompt for a damage type when this item is rolled. |
| **Remember Choice**<br>`rememberChoice` | On/Off | Off | Offer "Don't ask again this combat" on the damage type prompt. |
| **Choose When Cast**<br>`atCast` | On/Off | Off | Prompt once when the spell is cast and use that damage type for every later damage roll. |
| **Identifiers**<br>`identifiers` | Select Identifiers |  | Limit this feature to a list of specific items. |

## Used by

<details><summary>12 CPR items</summary>

[Ascendant Aspect (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Ascendant_Aspect_PAp4YG6yohnEPOjI.json), [Breath of the Dragon (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Breath_of_the_Dragon_fhUT1c4KOvrG1etZ.json), [Breath Weapon (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Breath_Weapon_MUGyGdVlz4BkKKp9.json), [Chromatic Bolt (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Chromatic_Bolt_FUCOkKvAmbq4Irus.json), [Chromatic Orb (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Chromatic_Orb_ikmfjwYJLw1uEQlo.json), [Elemental Burst (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Burst_xdAKLOooKn0GHG02.json), [Elemental Epitome (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Epitome_E1SgXHMI1cSDsEUX.json), [Elemental Rebuke (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Rebuke_elementalRebuke1.json), [Fangs of the Fire Snake (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Fangs_of_the_Fire_Snake_6dzndMAdWe9b9XJv.json), [Sculpted Explosion (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Sculpted_Explosion_qOKI3v6nPM1cunTj.json), [Spirit Guardians (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Spirit_Guardians_1Z3tR4yDPjQDHxbM.json), [Terrorizing Force (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Terrorizing_Force_hKX6vyT5XlMIOXAE.json)

</details>
