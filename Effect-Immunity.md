[Generics](../wiki/Generics) / Effect Immunity

# Effect Immunity

Skips targets that already have an effect from this item, or only the immunity effect with Skip Affected off. With Any
Source on, an immunity effect granted by another copy of this item also counts. Targets that succeed on the save gain
the chosen immunity effect. With Until Long Rest on, the immunity lasts until the owner finishes a long rest, tracked by an effect on the owner.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `effectImmunity` | activity | `activityTargeting`, `activityPreambleComplete`, `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Effect**<br>`effect` | Select Effect |  | Immunity effect on this item. |
| **Any Effects**<br>`skipAffected` | On/Off | On | Adjust targets that have any effect from this item. With this disabled, only targets with the immunity effect are changed. |
| **Any Source**<br>`anySource` | On/Off | Off | Also skips targets made immune by another creature's copy of this item. |
| **Always Immune**<br>`alwaysImmune` | On/Off | Off | Targets always gain immunity after the first roll, success or fail. |
| **Immune Handling**<br>`handling` | Choice | `remove` | How immune targets are handled on subsequent rolls. Choices: Immune Roll With Advantage, Immune Auto Succeed, Remove Immune Targets. |
| **Until Long Rest**<br>`untilLongRest` | On/Off | Off | The immunity lasts until the owner of this item finishes a long rest. |

## Used by

<details><summary>11 CPR items</summary>

[Bite (Wolf or Hybrid Form Only) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Bite__Wolf_or_Hybrid_Form_Only__I1FUGu4wAB7kTDl1.json), [Channel Divinity: Read Thoughts (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Channel_Divinity__Read_Thoughts_60aao2SnC2gwcPIj.json), [Chilling Gaze (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Chilling_Gaze_lpl5ysxuoiI5PF50.json), [Chilling Gaze (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Chilling_Gaze_pNbOu26vZbqEQhRZ.json), [Eye Burn (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Eye_Burn_djUt9od3JyR4J8gJ.json), [Finger of Doom (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Finger_of_Doom_tVniJ3cfbpJXTAxd.json), [Frightful Presence (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Frightful_Presence_KlV0dfSBv531H1jy.json), [Ghastly Visions (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Ghastly_Visions_zBJWdMXsusApWq2L.json), [Luring Song (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Luring_Song_1UTpDQ1HHJL13B9M.json), [Stench (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Stench_41Ooszgjr3GZTWNg.json), [Stench of Death (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Stench_of_Death_m1SrcSEi6Cry1U4S.json)

</details>
