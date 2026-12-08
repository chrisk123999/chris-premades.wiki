[Generics](../wiki/Generics) / End if Unaffected

# End if Unaffected

Ends the caster's concentration on this item when a use leaves no creature affected.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `endIfUnaffected` | item, activity | `itemRollFinished`, `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **End When**<br>`condition` | Choice | `failedSave` | End concentration on the spell when the roll has this outcome. Choices: No Failed Saves, No Targets, No Hits. |
| **Activity**<br>`activityId` | Activity |  | Only check uses of this activity. Leave empty to check every activity. |

## Used by

<details><summary>10 CPR items</summary>

[Banishment (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Banishment_FRDM1w1P29eWChZl.json), [Bestow Curse (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Bestow_Curse_E3iKd6QczqJIRwJg.json), [Crown of Madness (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Crown_of_Madness_3jCuuiMvtGrzmMYz.json), [Detect Thoughts (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Detect_Thoughts_SqEZFs2l9ieIt8Oj.json), [Enlarge/Reduce (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Enlarge_Reduce_5OjqPevPkxM3caRe.json), [Hold Person (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Hold_Person_qF1ZugZRSB3pK6Zv.json), [Hypnotic Pattern (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Hypnotic_Pattern_yGiPfUoUHZCpzfnZ.json), [Ray of Enfeeblement (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Ray_of_Enfeeblement_Op4z7Gk0bF85gYLJ.json), [Slow (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Slow_phbsplSlow000000.json), [Tasha's Hideous Laughter (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Tasha_s_Hideous_Laughter_a9VZzQtWDj5Zhymz.json)

</details>
