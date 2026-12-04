[Generics](../wiki/Generics) / Berserk

# Berserk

At the start of its owner's turn, rolls the item's activity while the owner is at or below the hit point threshold or
Bloodied. A total at or above the dice threshold applies the item's effect until the owner calms down or a Calm
Activity check passes.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `berserk` | item | `actorTurnStart`, `itemRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Hit Point Threshold**<br>`hpThreshold` | Number | `40` | The activity is rolled at the start of each turn while the owner has this many hit points or fewer. |
| **Bloodied**<br>`bloodied` | On/Off | Off | Roll while the owner is Bloodied instead of using the hit point threshold. The effect ends once it is no longer Bloodied instead of at full hit points. |
| **Dice Threshold**<br>`diceThreshold` | Number | `6` | A roll total at or above this applies the effect. |
| **Calm Activity**<br>`calmActivity` | Activity |  | Check activity another creature passes to calm the owner. A success ends the effect. |

## Used by

<details><summary>1 CPR item</summary>

[Berserk (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Berserk_D24B4681fPyokYWj.json)

</details>
