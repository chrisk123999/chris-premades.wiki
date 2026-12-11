[Generics](../wiki/Generics) / Effect Immunity

# Effect Immunity

Skips targets that already have an effect from this item, or only the immunity effect with Skip Affected off. With Any
Source on, an immunity effect granted by another copy of this item also counts. Targets that succeed on the save gain
the chosen immunity effect.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `effectImmunity` | activity | `activityPreambleComplete`, `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Effect**<br>`effect` | Select Effect |  | Immunity effect on this item, given to targets that succeed on the save. |
| **Skip Affected**<br>`skipAffected` | On/Off | On | Skip targets that already have any effect from this item. Off, only targets with the immunity effect are skipped. |
| **Any Source**<br>`anySource` | On/Off | Off | Also skips targets made immune by another creature's copy of this item. |

## Used by

<details><summary>9 CPR items</summary>

[Bite (Wolf or Hybrid Form Only) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Bite__Wolf_or_Hybrid_Form_Only__I1FUGu4wAB7kTDl1.json), [Chilling Gaze (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Chilling_Gaze_lpl5ysxuoiI5PF50.json), [Chilling Gaze (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Chilling_Gaze_pNbOu26vZbqEQhRZ.json), [Finger of Doom (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Finger_of_Doom_tVniJ3cfbpJXTAxd.json), [Frightful Presence (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Frightful_Presence_KlV0dfSBv531H1jy.json), [Ghastly Visions (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Ghastly_Visions_zBJWdMXsusApWq2L.json), [Luring Song (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Luring_Song_1UTpDQ1HHJL13B9M.json), [Stench (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Stench_41Ooszgjr3GZTWNg.json), [Stench of Death (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Stench_of_Death_m1SrcSEi6Cry1U4S.json)

</details>
