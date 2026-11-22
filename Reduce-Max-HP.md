[Generics](../wiki/Generics) / Reduce Max HP

# Reduce Max HP

Reduces the hit point maximum of the activity's targets by the damage dealt or by a rolled formula, once at least one
target is hit. Repeat uses add to the existing reduction from the same activity. A target whose reduction reaches
its hit point maximum is marked dead.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `reduceMaxHP` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Reduce By Roll**<br>`reduceByRoll` | Formula |  | Formula rolled once per use. Its total is used instead of the damage dealt. |
| **Half Damage**<br>`halfDamage` | On/Off | Off | Halve the reduction, rounded down. |
| **Check Saves**<br>`checkSaves` | On/Off | On | Only targets that failed the save are reduced. |
| **Remove On Save**<br>`removeOnSave` | On/Off | Off | With Check Saves on, a successful save removes the existing reduction from this activity. |
| **Short Rest Cures**<br>`shortRestCures` | On/Off | Off | The reduction ends on a short rest. |
| **Long Rest Cures**<br>`longRestCures` | On/Off | On | The reduction ends on a long rest. Ignored when Short Rest Cures is on. |
| **Damage Types**<br>`damageTypes` | Choices |  | Only damage of these types counts. Ignored when Reduce By Roll is set. |

## Used by

<details><summary>1 CPR item</summary>

[Crimson Lash Blade (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Crimson_Lash_Blade_ltKwNXraCOmygfgF.json)

</details>
