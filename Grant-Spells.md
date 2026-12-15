[Generics](../wiki/Generics) / Grant Spells

# Grant Spells

Grants the listed spells, always prepared, up to the owner's level in the chosen class. On an activity it grants
them when used; on the item when added. Set on the item to update them on level up and remove them on delete.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `grantSpells` | activity, item | `activityRollFinished`, `created`, `actorLevelChanged`, `deleted` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Spells**<br>`spells` | Text |  | Comma-separated spell identifiers, each with an optional class level like 3:hold-person. |
| **Class Identifier**<br>`classIdentifier` | Text |  | Class whose level unlocks each spell. Empty grants every listed spell. |

## Used by

<details><summary>3 CPR items</summary>

[Circle Spells (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Circle_Spells_IBCm1GolPwbUPUsl.json), [Spell Breaker (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Spell_Breaker_yO4hbl6dfvBoYrFX.json), [Star Map (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Star_Map_58m408k83ftpbtra.json)

</details>
