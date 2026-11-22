[Generics](../wiki/Generics) / Additional Targets

# Additional Targets

When its owner uses another matching item with at least one target, prompts to add nearby tokens as extra targets.
Once targets are added, this item or one of its activities is rolled. Declining the prompt adds no targets and rolls
nothing.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `additionalTargets` | item | `actorTargeting` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Damage Type**<br>`damageType` | Choices |  | Limit this feature by a list of dealt damage types. |
| **Healing Type**<br>`healingType` | Choices |  | Limit this feature by a list of dealt healing types. |
| **Identifiers**<br>`identifiers` | Select Identifiers |  | Limit this feature to a list of specific items. |
| **Item Types**<br>`itemType` | Choices |  | Limit this feature to certain item types. |
| **Disposition**<br>`disposition` | Choice | `ally` | Which tokens can be added, judged against the token range is measured from. |
| **Range**<br>`range` | Number | `5` | Distance in feet within which tokens can be added. |
| **Range From**<br>`rangeFrom` | Choice | `target` | Measure range from each target or from the attacker. |
| **Roll Activity**<br>`rollActivity` | Activity |  | Roll this activity when used. |
| **Roll Item**<br>`rollItem` | On/Off | Off | Roll this item when used. |
| **Additional Targets**<br>`targets` | Number | `1` | How many extra targets can be chosen. Any value below one is unlimited. |

## Used by

<details><summary>1 CPR item</summary>

[Words of Creation (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Words_of_Creation_VMdig7YJyIH7yUyE.json)

</details>
