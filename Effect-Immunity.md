[Generics](../wiki/Generics) / Effect Immunity

# Effect Immunity

Skips targets that already have an effect from this item, or only the immunity effect with Skip Affected off. Targets
that succeed on the save gain the chosen immunity effect.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `effectImmunity` | activity | `activityPreambleComplete`, `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Effect**<br>`effect` | Select Effect |  | Immunity effect on this item, given to targets that succeed on the save. |
| **Skip Affected**<br>`skipAffected` | On/Off | On | Skip targets that already have any effect from this item. Off, only targets with the immunity effect are skipped. |

## Used by

<details><summary>4 CPR items</summary>

[Bite (Wolf or Hybrid Form Only) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Bite__Wolf_or_Hybrid_Form_Only__I1FUGu4wAB7kTDl1.json), [Frightful Presence (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Frightful_Presence_KlV0dfSBv531H1jy.json), [Ghastly Visions (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Ghastly_Visions_zBJWdMXsusApWq2L.json), [Luring Song (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Luring_Song_1UTpDQ1HHJL13B9M.json)

</details>
