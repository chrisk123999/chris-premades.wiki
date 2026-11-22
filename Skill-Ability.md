[Generics](../wiki/Generics) / Skill Ability

# Skill Ability

Checks with the selected skills use whichever selected ability gives the highest modifier, counting ability check
bonuses. The skill's normal ability is kept on a tie.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `skillAbility` | item | `actorSituational` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Skills**<br>`skills` | Choices |  | Skills whose checks can switch ability. |
| **Abilities**<br>`abilities` | Choices |  | Abilities a check with one of the selected skills can use instead of its normal ability. |
| **Use Item**<br>`useItem` | On/Off | On | Use the item when a check switches ability, so the swap shows in chat. |

## Used by

<details><summary>1 CPR item</summary>

[Forest Sage (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Forest_Sage_pbl3Lh6kJULAD7ZT.json)

</details>
