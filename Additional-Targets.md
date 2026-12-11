[Generics](../wiki/Generics) / Additional Targets

# Additional Targets

Prompts to add nearby tokens as extra targets when an item matching certain criteria is used. Declining the prompt adds no targets.
The item or an activity on the item can optionally be rolled when additional targets are chosen.
This cannot be used with area of effect targeting.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `additionalTargets` | item | `actorTargeting` |

## Options

### Rolls

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Damage Type**<br>`damageType` | Choices |  | Limit this feature by a list of dealt damage types. |
| **Healing Type**<br>`healingType` | Choices |  | Limit this feature by a list of dealt healing types. |
| **Identifiers**<br>`identifiers` | Select Identifiers |  | Limit this feature to a list of specific items. |
| **Item Types**<br>`itemType` | Choices |  | Limit this feature to certain item types. |
| **Spell Level**<br>`spellLevel` | Choices |  | Limit this feature by spell level. |
| **Spell Classes**<br>`sourceClasses` | Text |  | Only trigger for spells from these comma-separated class identifiers. |
| **Spell School**<br>`spellSchool` | Choices |  | Limit this feature by spell school. |
| **First Spell Cast Only**<br>`firstCastOnly` | On/Off | Off | Skip sustained rolls of a spell, such as over-time damage or uses that spend no spell slot. Only the initial cast gets the bonus. |

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Disposition**<br>`disposition` | Choice | `ally` | Which tokens can be added, judged against the token range is measured from. |
| **Range**<br>`range` | Number | `5` | Distance in feet within which tokens can be added. |
| **Range From**<br>`rangeFrom` | Choice | `target` | Measure range from each target or from the attacker. |
| **Roll Activity**<br>`rollActivity` | Activity |  | Roll this activity when used. |
| **Roll Item**<br>`rollItem` | On/Off | Off | Roll this item when used. |
| **Original Target Limit**<br>`originalTargets` | Number | `1` | The normal target count must be equal to or less than this value. Any value below one is unlimited. |
| **Additional Targets**<br>`targets` | Number | `1` | How many extra targets can be chosen. Any value below one is unlimited. |

## Used by

<details><summary>3 CPR items</summary>

[Improved Reaper (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Improved_Reaper_WV58wXOEAAnw75rN.json), [Reaper (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Reaper_VlZyZJkU2Aurhh8Q.json), [Words of Creation (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Words_of_Creation_VMdig7YJyIH7yUyE.json)

</details>
