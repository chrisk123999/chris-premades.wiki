[Generics](../wiki/Generics) / Action Dismissal

# Action Dismissal

Deletes the item once it is used. With Dismiss Summon on, the summon that owns the item is dismissed instead.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `actionDismissal` | item | `itemRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Activity**<br>`activityId` | Activity |  | Only delete the item when this activity is used. Leave blank to delete it on any activity. |
| **Dismiss Summon**<br>`summon` | On/Off | Off | Dismiss the summon that owns this item instead of deleting the item. |

## Used by

<details><summary>1 CPR item</summary>

[Explosive Cannon (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Explosive_Cannon_xNaVmsxhMqUU6YVi.json)

</details>
