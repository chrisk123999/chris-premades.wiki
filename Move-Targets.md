[Generics](../wiki/Generics) / Move Targets

# Move Targets

Lets each target of the activity, or its user, move once the roll finishes, without provoking opportunity attacks. The
mover's owner picks the destination with a crosshair. Without a fixed distance, creatures with no walking speed do not move.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `moveTargets` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Speed Fraction**<br>`fraction` | Number | `0.5` | Share of each target's walking speed it can move. 0.5 is half its speed. |
| **Distance**<br>`distance` | Number | `0` | Fixed distance in feet each target can move. Above 0 it replaces Speed Fraction. |
| **Move User**<br>`self` | On/Off | Off | The activity's user moves instead of its targets. |

## Used by

<details><summary>2 CPR items</summary>

[Invoke Hell: Grand Strategist (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Invoke_Hell__Grand_Strategist_dc2gMv9DHDme54e9.json), [Shifting: Swiftstride (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Shifting__Swiftstride_xgDqJNjImmTf2f9R.json)

</details>
