[Generics](../wiki/Generics) / Failed By Amount

# Failed By Amount

Rolls the trigger activities against each target that failed the activity's save by at least the configured amount.
A failed save with no rolled total, such as an automatic failure, does not count. With Drop to 0 on, those targets
also drop to 0 hit points unless they are immune to the Exempt Condition.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `failedByAmount` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Amount**<br>`amount` | Number | `5` | Targets whose save total is at least this much below the DC trigger the activities. |
| **Trigger Activities**<br>`triggerActivities` | Activities |  | Activities on this item rolled against those targets. |
| **Replace Effects**<br>`replaceEffects` | On/Off | Off | Remove this activity's own effects from those targets before the trigger activities apply theirs. |
| **Drop to 0**<br>`dropToZero` | On/Off | Off | Targets that fail by the amount also drop to 0 hit points. |
| **Exempt Condition**<br>`exemptCondition` | Choice |  | Targets immune to this condition keep their hit points. Choices: None. |

## Used by

<details><summary>10 CPR items</summary>

[Bite (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Bite_xHSWoijAwlHQnPs7.json), [Death Gaze (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Death_Gaze_X04Cyao3WfXvvkjd.json), [Gibbering (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Gibbering_EcpZhlxsXe8s1p4Y.json), [Hand Crossbow (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Hand_Crossbow_1ko1QYKrnxMEqHCS.json), [Hand Crossbow (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Hand_Crossbow_I1mlDaKijan8ebPL.json), [Hand Crossbow (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Hand_Crossbow_rGV6J1Wbvf6S03uN.json), [Petrifying Gaze (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Petrifying_Gaze_3NiGK3eOkIIsJ2jy.json), [Shortbow (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Shortbow_VmW7Apix7TmewTku.json), [Sting (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Sting_4Q9gYkbV4pShRAOX.json), [Sting (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Sting_arFXGfTbozKnAr9G.json)

</details>
