[Generics](../wiki/Generics) / Regeneration

# Regeneration

Rolls the item's healing activity at the start of its owner's turn unless the owner is at full hit points or immune
to healing. Damage of a chosen type or a critical hit blocks the next regeneration. Without Zero HP, an owner at 0
hit points stays alive until a turn where it doesn't regenerate.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `regeneration` | item | `targetRollFinished`, `actorTurnStart` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Damage Types**<br>`damageTypes` | Choices | `acid`, `fire` | Damage of these types blocks regeneration at the start of the owner's next turn. |
| **Damage Threshold**<br>`threshold` | Number | `0` | When above 0, damage of the chosen types only halves the next regeneration. It blocks it when the owner is at 0 hit points and takes at least this much of one type. |
| **Requires 1 Hit Point**<br>`zeroHP` | On/Off | Off | No regeneration while the owner has 0 hit points, and the owner dies normally at 0 hit points. |
| **Critical Hits Block**<br>`critical` | On/Off | Off | A critical hit blocks the next regeneration. |
| **Show Icons**<br>`showIcons` | On/Off | Off | Show the blocked and halved effects on the token. |

## Used by

<details><summary>1 CPR item</summary>

[Regeneration (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Regeneration_Hfn5I1O4NEqBXvAR.json)

</details>
