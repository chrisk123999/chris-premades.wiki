[Generics](../wiki/Generics) / Engulf

# Engulf

Engulfs each target the activity hits, or each target when it has no attack, by copying the chosen effect onto it.
Targets that don't fit are skipped. Engulfed tokens move with the engulfer, and the Turn Start Activity rolls against
them at the start of its turn. Each engulfed creature rolls the Escape Activity at the start of its own turn.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| **Engulf**<br>`engulf` | activity | `activityPreambleComplete`, `activityRollFinished`, `actorTurnStart`, `actorEveryTurn` |
| **Engulf Escape**<br>`engulfEscape` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Effect**<br>`effect` | Select Effect |  | Effect on this item copied onto each engulfed target. |
| **Check Saves**<br>`checkSaves` | On/Off | On | Only targets that failed the save are engulfed. *`engulf` only.* |
| **Max**<br>`max` | Number | `0` | Number of creatures the engulfer can hold. A creature of Max Size fills it alone. 0 has no limit. *`engulf` only.* |
| **Max Size**<br>`maxSize` | Choice |  | Targets larger than this size are not engulfed. Choices: None. *`engulf` only.* |
| **Center Token**<br>`centerToken` | On/Off | On | Move engulfed tokens to the engulfer's center. *`engulf` only.* |
| **Turn Start Activity**<br>`turnStartActivity` | Activity |  | Activity rolled against every engulfed creature at the start of the engulfer's turn. *`engulf` only.* |
| **Escape Activity**<br>`escapeActivity` | Activity |  | Save rolled by each engulfed creature at the start of its own turn. On a success, it escapes. *`engulf` only.* |
| **Move Out**<br>`moveOut` | On/Off | On | A creature that saves or escapes picks a space within 5 feet of the engulfer. |

## Used by

<details><summary>2 CPR items</summary>

[Engulf (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Engulf_J2YKsxDLREvcbLp0.json), [Engulfing Nightmare (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Engulfing_Nightmare_YjQmHxmxuluy3qKq.json)

</details>
