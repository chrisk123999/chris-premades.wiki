[Generics](../wiki/Generics) / Falling Attack

# Falling Attack

The user falls onto its target, using the rule for falling onto a creature unless a stat block option is set.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `fallingAttack` | activity | `activityPreambleComplete`, `activityDamageRoll`, `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **DC**<br>`dc` | Number | `15` | DC of the target's Dexterity save against sharing the user's falling damage and being knocked prone. |
| **Damage per 10 Feet**<br>`perTenFeet` | Formula |  | Replaces the activity's damage with this formula, rolled once per 10 feet fallen, and turns off the falling onto a creature rule. |
| **Max**<br>`maxSteps` | Number | `0` | Caps how many times Damage per 10 Feet applies, with 0 meaning no cap. |
| **Fall Damage on Miss**<br>`selfOnMiss` | On/Off | Off | The user takes half the falling damage on a miss and none on a hit, instead of following the falling onto a creature rule. |
| **Fall Damage Reduction**<br>`selfReduction` | Number | `0` | Reduces the user's falling damage by this amount instead of following the falling onto a creature rule. |

## Used by

<details><summary>1 CPR item</summary>

[Drop (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Drop_M454bD3gSUT12NkF.json)

</details>
