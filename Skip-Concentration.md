[Generics](../wiki/Generics) / Skip Concentration

# Skip Concentration

Grants automatic success on concentration checks triggered by item rolls when the configured conditions are met.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `skipConcentration` | effect, activity, item | `targetDamageComplete` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Protected Concentration Items**<br>`items` | Select Identifiers |  | Limit this feature to a list of specific items. |
| **Identifiers**<br>`damageSources` | Select Identifiers |  | Damage from these item identifiers cannot break concentration. |
| **Damage Type**<br>`damageTypes` | Choices |  | Limit this feature by a list of dealt damage types. |
| **Spell Schools**<br>`spellSchools` | Choices |  | Concentration can't be broken for spells from these schools. |
| **Creature Types**<br>`creatureTypes` | Choices |  | Damage from these creature types cannot break concentration. |

## Used by

<details><summary>2 CPR items</summary>

[Focused Conjuration (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Focused_Conjuration_686xt17OMrUi6sBt.json), [Guided Precision (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Guided_Precision_4q1CvHJ3DJKoL4rV.json)

</details>
