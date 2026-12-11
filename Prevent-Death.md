[Generics](../wiki/Generics) / Prevent Death

# Prevent Death

Offers to use this item when a hit would drop a creature from above 0 hit points to 0, and keeps it above 0
instead. The item needs a use remaining. With confirm on, each trigger asks the owner first. Once it keeps a creature
up, it runs the `preventDeath` called event with the item and the workflow. The use activity rolls once the
triggering roll finishes, after its damage is applied.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `preventDeath` | item | `targetDamageComplete`, `sceneDamageComplete`, `sceneRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Confirm**<br>`confirm` | On/Off | On | Ask the owner before keeping the creature up. Off applies it on its own. |
| **Include Killed Outright**<br>`killedOutright` | On/Off | Off | Also trigger when the damage would kill the creature outright. |
| **Killed Outright Only**<br>`deathOnly` | On/Off | Off | Only trigger when the damage would kill the creature outright. |
| **Survival Save Activity**<br>`saveActivity` | Activity |  | Roll this activity when the feature is used; a failed save stops it from preventing death. |
| **Add Damage Dealt to DC**<br>`dcFromDamage` | On/Off | Off | Add the damage taken to the survival save DC. |
| **Ignore Critical Hits**<br>`excludeCritical` | On/Off | Off | Critical hits don't trigger the feature. |
| **Ignored Damage Types**<br>`excludeDamageTypes` | Choices |  | Damage that includes one of these types doesn't trigger the feature. |
| **Display**<br>`display` | On/Off | On | Roll this item when the feature triggers and no use or survival save activity is set. |
| **Hit Points Left**<br>`targetHP` | Text |  | Formula for the hit points the creature is left on. Blank leaves it on 1. |
| **Apply Healing Resistance and Immunity**<br>`healingTraits` | On/Off | Off | Healing immunity stops the feature; healing resistance halves the hit points left. |
| **Use Activity**<br>`useActivity` | Activity |  | Roll this activity when the feature triggers, in place of the item. |
| **Required Summons**<br>`requiredSummons` | Select Identifiers |  | Only trigger while the owner has a summon created by an item with one of these identifiers. |
| **Required Effects**<br>`requiredEffects` | Select Identifiers |  | Only trigger while the actor or one of its items has an effect with one of these identifiers. |
| **Range**<br>`range` | Text | `0` | Also protect other creatures within this distance. 0 protects only the owner. |
| **Allies Only**<br>`alliesOnly` | On/Off | On | With a range set, only protect allies of the owner. |
| **Protect Others Only**<br>`othersOnly` | On/Off | Off | Never protect the owner. |

## Used by

<details><summary>10 CPR items</summary>

[Fighting Spirit (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Fighting_Spirit_taV6iVef8CZ7z3H5.json), [I Survived to Tell the Tale (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/I_Survived_to_Tell_the_Tale_yvq4wzw6U8PRrhus.json), [Misty Escape (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Misty_Escape_BB1c2oOYCdQ1Tqtw.json), [Relentless Endurance (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Relentless_Endurance_NyIoFgUzxqO7lUnX.json), [Rite Revival (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Rite_Revival_tpIfZf2NJiYm1xZX.json), [Stage 2 Boon: Undead Resilience (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Stage_2_Boon__Undead_Resilience_Aed76iFGFq7UC7kx.json), [Strength Before Death (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strength_Before_Death_lGMt7ZTesValr7X8.json), [Strength of the Grave (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strength_of_the_Grave_040PvjCVonVk7uwr.json), [Undead Fortitude (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Undead_Fortitude_05eLG32DTWM34hxz.json), [You Die on My Command! (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/You_Die_on_My_Command__THJqJL69kBKPJQcd.json)

</details>
