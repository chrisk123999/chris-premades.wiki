[Generics](../wiki/Generics) / Ability Drain

# Ability Drain

Lowers an ability score of each hit target, or each target that fails the save, by a rolled amount. Drains stack, and
a score of 0 marks the target dead.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `abilityDrain` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Ability**<br>`ability` | Choice | `str` | Ability score that is lowered. |
| **Formula**<br>`formula` | Formula | `1d4` | Rolled for each target. Its total lowers the score. |
| **Ends On**<br>`expire` | Choice | `short` | The rest that ends the reduction. A short rest ending also covers long rests. Choices: DND5E.REST.Short.Label, DND5E.REST.Long.Label, None. |

## Used by

<details><summary>2 CPR items</summary>

[Draining Swipe (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Draining_Swipe_xOtL2vkDe5U8cIC0.json), [Strength Drain (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Strength_Drain_LRLfajejg58C0WM4.json)

</details>
