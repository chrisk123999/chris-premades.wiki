[Generics](../wiki/Generics) / Reroll With Bonus

# Reroll With Bonus

Rerolls a d20 roll with an added bonus and keeps the new result, with one variant each for ability checks, saving
throws, skill checks and tool checks. The discarded roll stays visible on the chat card. When the reroll consumes the
roll activity's costs, the owner confirms first and the reroll is skipped if the costs can't be paid. With an Ally
Range, the reroll is offered on allies' rolls within that range instead of the owner's.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| **Reroll Check with Bonus**<br>`rerollCheckWithBonus` | item | `actorBonus`, `nearbyBonus` |
| **Reroll Save with Bonus**<br>`rerollSaveWithBonus` | item | `actorBonus`, `nearbyBonus` |
| **Reroll Skill with Bonus**<br>`rerollSkillWithBonus` | item | `actorBonus`, `nearbyBonus` |
| **Reroll Tool with Bonus**<br>`rerollToolWithBonus` | item | `actorBonus`, `nearbyBonus` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Formula**<br>`bonus` | Formula |  | Formula added to the reroll. |
| **Abilities**<br>`ability` | Choices |  | Only reroll rolls that use these abilities. Leave empty to allow every ability. |
| **Failed Only**<br>`failedOnly` | On/Off | On | Only reroll failed rolls. A roll without a DC counts as failed. |
| **Once Per Roll**<br>`oncePerRoll` | On/Off | On | Only reroll once per roll. |
| **Consume**<br>`consume` | Choice | Off | Consume costs on every reroll, or only when the reroll succeeds. With a roll activity set, the reroll needs that activity's costs to be payable. Choices: None, Consume, Consume On Success. |
| **Roll Activity**<br>`rollActivity` | Activity |  | Roll this activity when used. |
| **Roll Item**<br>`rollItem` | On/Off | On | Roll this item when used. |
| **Ally Range**<br>`distance` | Number | `0` | Offer the reroll to allies within this distance instead of the owner. The owner confirms and the activity is used. |
| **Skills**<br>`skill` | Choices |  | Only reroll checks with these skills. Leave empty to allow every skill. *`rerollSkillWithBonus` only.* |
| **Tools**<br>`tool` | Choices |  | Only reroll checks with these tools. Leave empty to allow every tool. *`rerollToolWithBonus` only.* |

## Used by

<details><summary>6 CPR items</summary>

[Diamond Soul (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Diamond_Soul_i0mtHqGkAqj7rA5t.json), [Disciplined Survivor (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Disciplined_Survivor_TUc7wKREEKvyitLw.json), [Draconic Disciple (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Draconic_Disciple_2BQTU8whnhqdLzKM.json), [Indomitable (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Indomitable_sIrrrlV7gTOFp7UK.json), [Shared Resilience (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Shared_Resilience_XLD0KdEH0EXoaKrY.json), [Unbreakable (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Unbreakable_0JsT0Fqz8og5ocDI.json)

</details>
