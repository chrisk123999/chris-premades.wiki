[Generics](../wiki/Generics) / Movement Bonus Activity

# Movement Bonus Activity

After a straight-line move toward the target, a hit adds bonus damage and rolls follow-up activities, then offers the
Follow-Up Item against a prone target. One charge per turn, in combat only.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `movementBonusActivity` | activity | `activityDamageRollBonuses`, `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Distance**<br>`distance` | Text | `20` | Feet the attacker must move in a straight line right before the hit. |
| **Damage Bonus**<br>`bonus` | Formula |  | Damage added to the hit. |
| **Max Size**<br>`maxSize` | Choice |  | Targets larger than this size get neither the bonus nor the activities. Choices: None. |
| **Size Limits Bonus**<br>`sizeLimitsBonus` | On/Off | On | Max Size also limits the damage bonus. Off limits only the follow-up activities. |
| **Consume on Miss**<br>`consumeOnMiss` | On/Off | Off | A miss after the movement also spends it. |
| **Trigger Activities**<br>`triggerActivities` | Activities |  | Activities on this item rolled against the hit targets. |
| **Follow-Up Item**<br>`followUpItem` | Text |  | Identifier of an item on the attacker offered against a prone target after the trigger activities. |

## Used by

<details><summary>8 CPR items</summary>

[Beast's Strike (Land) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Beast_s_Strike__Land__6swFNQM6iWf9tWQ8.json), [Claw (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Claw_7ERei4ql3N6P4Fr9.json), [Gore (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Gore_FqFCwI6Kt1AnRYYh.json), [Javelin (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Javelin_yJN4uKbeYPVTA3YI.json), [Pike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Pike_fiEgRbFMSON2H9EF.json), [Talon (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Talon_7LzfwKsly3wLKn0b.json), [Talons (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Talons_UNjO2e7IF7YOkQ9x.json), [Tusk (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Tusk_R5RR5863LHTXJ4Qy.json)

</details>
