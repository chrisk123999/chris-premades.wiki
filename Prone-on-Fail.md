[Generics](../wiki/Generics) / Prone on Fail

# Prone on Fail

Knocks prone each target that fails the activity's save. On an attack activity, only targets it hit count. With a
maximum size, larger targets are not knocked prone. Adds `prone` to the workflow's `conditions` property.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `proneOnFail` | activity | `activityPreItemRoll`, `activityPreambleComplete`, `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Skip Prone Targets**<br>`skipProne` | On/Off | Off | Targets that are already prone or immune to prone are removed before the save. The use is canceled when no target is left. |
| **Max Size**<br>`maxSize` | Choice |  | Targets larger than this size are not knocked prone. Choices: None. |

## Used by

<details><summary>23 CPR items</summary>

[Backbreaker (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2014/Backbreaker_SnUYX0tU6myTd7of.json), [Bite (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Bite_oUzrAH1V6EMpMV5t.json), [Charge (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Charge_WzylUDEmPGX9BKIr.json), [Cunning Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Cunning_Strike_DxF2Sv4IKV8iPR7c.json), [Destructive Wave (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Destructive_Wave_aJtGlHwxODWlWGwI.json), [Dispater's Interdiction: Telekinetic Seal (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Dispater_s_Interdiction__Telekinetic_Seal_r3FOmgo06UG2VXqn.json), [Earth Tremor (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Earth_Tremor_J9fweMD18JE61Tuw.json), [Elemental Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Strike_elementalStrike1.json), [Grease (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Grease_6tJJpvWH56Hq45i9.json), [Investiture of Stone (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Investiture_of_Stone_VDEXvMHfoWT7XHRo.json), [Maneuvers: Trip Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Trip_Attack_CaTfGxVOTtY8Fzky.json), [Power of the Wilds (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Power_of_the_Wilds_9WsP7JhSdUoVLv4Z.json), [Repulsion Breath (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Repulsion_Breath_R4aOk7Dbqx2Iib4V.json), [Sapping Sting (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Sapping_Sting_fzd1vNjcyBMKEHmN.json), [Shove (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2014/Shove_ga6foNaesV3UJFKm.json), [Sleet Storm (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Sleet_Storm_8QPh6sLXEBP9oVT1.json), [Strike of the Giants: Hill Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Hill_Strike_BN5lfqWOvlppO1Pn.json), [Thunderous Smite (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Thunderous_Smite_vpUJ0FpXiaJfKzX1.json), [Tidal Wave (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Tidal_Wave_88BDPjCotisXf8hD.json), [Topple (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2014/Topple_y2fC0yfiBAR9Ze3P.json), [Totemic Attunement: Elk (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Totemic_Attunement__Elk_S2Wi0g1HJPCIXODN.json), [Totemic Attunement: Wolf (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Totemic_Attunement__Wolf_JdpSrRdFPBWqgMfn.json), [Unarmed Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2024/Unarmed_Strike_OEaoocaDgDveYENy.json)

</details>
