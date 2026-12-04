[Generics](../wiki/Generics) / Failed By Amount

# Failed By Amount

Rolls the trigger activities against each target that failed the activity's save by at least the configured amount.
A failed save with no rolled total, such as an automatic failure, does not count.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `failedByAmount` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Amount**<br>`amount` | Number | `5` | Targets whose save total is at least this much below the DC trigger the activities. |
| **Trigger Activities**<br>`triggerActivities` | Activities |  | Activities on this item rolled against those targets. |

## Used by

<details><summary>1 CPR item</summary>

[Petrifying Gaze (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Petrifying_Gaze_3NiGK3eOkIIsJ2jy.json)

</details>
