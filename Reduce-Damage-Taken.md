[Generics](../wiki/Generics) / Reduce Damage Taken

# Reduce Damage Taken

Rolls an activity to reduce damage taken by the owner, or by creatures near it, when a hit deals damage. The roll total
is subtracted from the damage. A reaction activity is skipped once the owner's reaction is spent.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `reduceDamageTaken` | item | `sceneDamageFlatReductions` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Reduction Activity**<br>`rollActivity` | Activities |  | The first of these activities whose costs can be paid is rolled. Its roll total is subtracted from the damage. |
| **Range**<br>`range` | Text | `0` | Also protect other creatures within this distance. 0 protects the owner only. |
| **Allies Only**<br>`alliesOnly` | On/Off | On | With a range set, only allies of the owner are protected. |
| **Damage Source**<br>`source` | Choice | `any` | Kind of damage that can be reduced. Magical covers spells, magical items and activities with magical effects or damage. Choices: Any, Spells and Magical Effects, Attacks. |
| **Attack Type**<br>`attackType` | Choice |  | Only attacks of this type are affected. |
| **Damage Types**<br>`damageTypes` | Choices |  | Limit this feature by a list of dealt damage types. |
| **Not While Incapacitated**<br>`skipIncapacitated` | On/Off | Off | Does not trigger while the owner is incapacitated. |
| **Source Must Be Visible**<br>`seeSource` | On/Off | Off | Only triggers when the owner can see the creature dealing the damage. |
| **Prompt Before Use**<br>`confirm` | On/Off | On | Prompts the owner before the reduction is used. |

## Used by

<details><summary>9 CPR items</summary>

[Deflect Missiles (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Deflect_Missiles_yGDCCQ3C8WLWpxUO.json), [Hadozee Dodge (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Hadozee_Dodge_loUxuwkxjNuaUobQ.json), [Interdict Boons: Abating Seal (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Interdict_Boons__Abating_Seal_pxZq2puFz6G400tP.json), [Maneuvers: Parry (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Parry_ylZRlBy4Hbtfd7LB.json), [Psionic Power (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Psionic_Power_EQqyh8qwPUw3zZmo.json), [Righteous Heritor: Soothe Pain (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Righteous_Heritor__Soothe_Pain_q2vsMmA2WFBkCayT.json), [Spellfire Spark (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Spellfire_Spark_cU1ZMfiTcsbYeQPy.json), [Stone's Endurance (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Stone_s_Endurance_Lu6ydV2zswTqd6s0.json), [Stone's Endurance (Stone Giant) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Stone_s_Endurance__Stone_Giant__9u3fwd8OdONUU1BU.json)

</details>
