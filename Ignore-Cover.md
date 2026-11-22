[Generics](../wiki/Generics) / Ignore Cover

# Ignore Cover

Lets the actor's single-target attacks ignore cover up to the chosen level by adding an attack bonus equal to the
target's cover bonus. Ignoring total cover sets the activity's `midiProperties.ignoreFullCover` for that use. An
unequipped item does not apply.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `ignoreCover` | effect, item | `actorPreTargeting`, `actorAttackRollBonuses` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Attack Type**<br>`attack` | Choice |  | Only attacks of this type are affected. |
| **Cover**<br>`cover` | Choice | `2` | Highest level of cover the attack ignores. |

## Used by

<details><summary>4 CPR items</summary>

[Infusion: Enhanced Arcane Focus (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Infusion__Enhanced_Arcane_Focus_L9GcuVfE6XLhYDHf.json), [Wand of the War Mage, +1 (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Wand_of_the_War_Mage___1_nF7VnZXKKG8gX3Of.json), [Wand of the War Mage, +2 (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Wand_of_the_War_Mage___2_Vbj5YHD1XML7SG2E.json), [Wand of the War Mage, +3 (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Wand_of_the_War_Mage___3_ccuiC18C2HvOF02J.json)

</details>
