[Generics](../wiki/Generics) / Roll for Activity

# Roll for Activity

Rolls the other activities of the item whose names contain the activity's utility roll total, against the same
targets. With Reroll on, an outcome with no uses left rolls the activity again. With a Maximum formula, the chosen
activities roll instead when the total is at or below it.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `rollForActivity` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Activities**<br>`activities` | Activities |  | Outcome activities matched against the roll total by name. Empty uses every other activity on the item. |
| **Maximum**<br>`maximum` | Formula |  | Roll the chosen activities when the total is at or below this formula, instead of matching activity names. |
| **Reroll**<br>`reroll` | On/Off | On | Roll again when the matched activity has no uses left. |

## Used by

<details><summary>5 CPR items</summary>

[Chaos Blade (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Chaos_Blade_2yk63B6ebvyxNcgC.json), [Chaos Claw (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Chaos_Claw_cuIp5hoyIBrPeD8j.json), [Chaos Staff (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Chaos_Staff_PmUG1IZhFsbf4bPu.json), [Divine Intervention (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Divine_Intervention_qPrVelysK7cztiQK.json), [Malfunction (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Malfunction_s94oPqRNmflXg1KL.json)

</details>
