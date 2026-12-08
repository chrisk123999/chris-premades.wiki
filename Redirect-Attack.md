[Generics](../wiki/Generics) / Redirect Attack

# Redirect Attack

Offers to redirect an attack against the item's owner to another nearby creature by using the item. Nothing is offered
once the owner's reaction is spent.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `redirectAttack` | item | `targetTargeting` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Activity**<br>`activityId` | Activity |  | Activity rolled when the attack is redirected. Leave blank to use the item. |
| **Range**<br>`range` | Number | `5` | Maximum distance between the creature being attacked and the new target. |
| **Disposition**<br>`disposition` | Choice |  | Only creatures with this disposition toward the creature being attacked can become the new target. Choices: All. |
| **Size Limit**<br>`sizes` | Choices |  | Limit the new target to these sizes. |
| **Swap Places**<br>`swapPlaces` | On/Off | Off | The creature being attacked and the new target swap places. |
| **Require Cover**<br>`requireCover` | On/Off | Off | Only offer the redirect while the creature being attacked has cover from the attacker. |

## Used by

<details><summary>2 CPR items</summary>

[Misdirection (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Misdirection_PtwClfjULdIbc1Xj.json), [Redirect Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Redirect_Attack_mXbkEpeb886JTk11.json)

</details>
