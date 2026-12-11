[Generics](../wiki/Generics) / Sunlight Sensitivity

# Sunlight Sensitivity

Gives disadvantage on attacks and the chosen checks and saves while the owner's token stands in the chosen light,
and lowers the covered passive scores by 5. Initiative counts as a Dexterity check.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `sunlightSensitivity` | effect, item | `actorContext`, `actorSituational`, `actorContext`, `actorSituational`, `actorContext`, `actorSituational`, `actorContext`, `actorSituational`, `actorAttackRollConfig`, `actorPreInitiative`, `actorMoved` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Light Level**<br>`lightLevel` | Choice | `bright` | Light the owner's token must stand in. Any applies everywhere. Choices: Any, Bright Light, Dim Light. |
| **Confirm**<br>`confirm` | On/Off | On | Offer disadvantage as a roll option and ask before attacks. Off applies it on its own. |
| **Attack Rolls**<br>`attack` | On/Off | On | Disadvantage on the owner's attack rolls. |
| **All Rolls**<br>`allRolls` | On/Off | Off | Disadvantage on every ability check, saving throw, skill check and tool check. |
| **Check Abilities**<br>`check` | Choices |  | Ability checks that get disadvantage. |
| **Save Abilities**<br>`save` | Choices |  | Saving throws that get disadvantage. |
| **Skills**<br>`skill` | Choices | `prc` | Skill checks that get disadvantage. |
| **Tools**<br>`tool` | Choices |  | Tool checks that get disadvantage. |
| **Label**<br>`label` | Text |  | Roll option label. Defaults to the item name. |

## Used by

<details><summary>9 CPR items</summary>

[Light Sensitivity (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Light_Sensitivity_LSRTetUQecthdnIp.json), [Stage 2 Flaw: Greater Sanguine Curse (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Stage_2_Flaw__Greater_Sanguine_Curse_CKNgiW7HwuYAz1gU.json), [Sunlight Hypersensitivity (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Sunlight_Hypersensitivity_BqK6514fuSGtJ5zx.json), [Sunlight Sensitivity (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Sunlight_Sensitivity_aTiP1F9q4qa9Rfst.json), [Sunlight Weakness (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Sunlight_Weakness_AoZNuNrqrZmn44LO.json), [Vampire Weakness (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Vampire_Weakness_5l1BYrDERQrYr6Ga.json), [Vampire Weakness (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Vampire_Weakness_74WXAl3DmPsb9s9U.json), [Vampire Weaknesses (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Vampire_Weaknesses_EYjZbcaC1WaYgXQY.json), [Vampire Weaknesses (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Vampire_Weaknesses_UTnwYJe3ob26GI6v.json)

</details>
