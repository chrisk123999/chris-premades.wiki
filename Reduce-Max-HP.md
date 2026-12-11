[Generics](../wiki/Generics) / Reduce Max HP

# Reduce Max HP

Reduces the hit point maximum of the activity's targets by the damage dealt or by a rolled formula, once at least one
target is hit. Repeat uses add to the existing reduction from the same activity. A target whose reduction reaches
its hit point maximum is marked dead. With a Parent Effect chosen, the reduction ends when the target loses the effect
this item applied from it.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `reduceMaxHP` | activity | `activityRollFinished`, `castEnchantmentRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Reduce By Roll**<br>`reduceByRoll` | Formula |  | Formula rolled once per use. Its total is used instead of the damage dealt. |
| **Half Damage**<br>`halfDamage` | On/Off | Off | Halve the reduction, rounded down. |
| **Check Saves**<br>`checkSaves` | On/Off | On | Only targets that failed the save are reduced. |
| **Remove On Save**<br>`removeOnSave` | On/Off | Off | With Check Saves on, a successful save removes the existing reduction from this activity. |
| **Short Rest Cures**<br>`shortRestCures` | On/Off | Off | The reduction ends on a short rest. |
| **Long Rest Cures**<br>`longRestCures` | On/Off | On | The reduction ends on a long rest. Ignored when Short Rest Cures is on. |
| **Parent Effect**<br>`parentEffect` | Select Effect |  | The reduction ends when the target loses the effect this item applied from the chosen effect. |
| **Damage Types**<br>`damageTypes` | Choices |  | Only damage of these types counts. Ignored when Reduce By Roll is set. |

## Used by

<details><summary>12 CPR items</summary>

[Bite (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Bite_9o9koG9c4CKVGaZM.json), [Bite (Bat or Vampire Form Only) (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Bite__Bat_or_Vampire_Form_Only__EVTLjiky5UWTSF4t.json), [Crimson Lash Blade (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Crimson_Lash_Blade_ltKwNXraCOmygfgF.json), [Death Lance (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Death_Lance_zBOJjanJP4bdU7DI.json), [Draining Kiss (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Draining_Kiss_gydZV15y7t4uxbGg.json), [Enervating Focus (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Enervating_Focus_VFlC2R9BbKsy0ZYO.json), [Gauntlets of Eldritch Ferocity (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Gauntlets_of_Eldritch_Ferocity_5m9etzACAdotqHMt.json), [Nightmare Haunting (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Nightmare_Haunting_n4ffYrO8q3fKRnQD.json), [Proboscis (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Proboscis_oifBO55nBgUYXpqT.json), [Rotting Fist (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Rotting_Fist_8AyF7wf6ZLNXItgb.json), [Slam (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Slam_oEhh4OtcFdD3JpEs.json), [Tentacle (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Tentacle_ChJKj9JhPePoGnt5.json)

</details>
