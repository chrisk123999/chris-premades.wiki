[Generics](../wiki/Generics) / Hit Dice Formula

# Hit Dice Formula

Modifies the hit dice formula. Add roll modifiers, multipliers, a minimum, bonuses, or maximize
the base die rather than rolling.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `hitDice` | effect, item | `actorSituational` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Prompt to Use**<br>`prompt` | On/Off | Off |  |
| **Modifiers**<br>`modifier` | Text |  | Dice modifiers attached to the base hit die, such as `r1<3`. Write multiple modifiers together: `min2r1adv` |
| **Hit Dice Bonus**<br>`bonus` | Formula |  | Add terms to the formula. |
| **Minimum Roll**<br>`minimum` | Number | `-1` | Change the minimum possible result. A setting less than 0 retains the DND default. The highest value is used when many macros set a minimum. |
| **Maximize**<br>`maximize` | On/Off | Off | Replace the die term with the value of its highest face. |
| **Multiplier**<br>`multiplier` | Number | `-1` | Add a multiplier to the end of the formula. This stacks with multipliers from other sources. A setting less than 0 is ignored. |
| **Single Use**<br>`singleUse` | On/Off | Off | An active effect holding this macro will be deleted when the next hit die is rolled. |

## Used by

<details><summary>1 CPR item</summary>

[Black Blood Healing (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Black_Blood_Healing_1GCXtAh9td37ZiMb.json)

</details>
