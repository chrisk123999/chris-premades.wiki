[Generics](../wiki/Generics) / Move Targets

# Move Targets

Lets each target of the activity move once the roll finishes, without provoking opportunity attacks. The target's
owner picks the destination with a crosshair. Targets with no walking speed do not move.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `moveTargets` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Speed Fraction**<br>`fraction` | Number | `0.5` | Share of each target's walking speed it can move. 0.5 is half its speed. |

## Used by

<details><summary>1 CPR item</summary>

[Invoke Hell: Grand Strategist (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Invoke_Hell__Grand_Strategist_dc2gMv9DHDme54e9.json)

</details>
