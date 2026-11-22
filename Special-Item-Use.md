[Generics](../wiki/Generics) / Special Item Use

# Special Item Use

Uses an activity from another of the user's items on the same targets once the roll finishes. The user picks the item
and the activity when more than one qualifies. Hidden activities and activities that cannot be used are skipped. An
`attackTypes` config on this item limits the choice to attack activities of those attack types.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `specialItemUse` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Identifiers**<br>`identifiers` | Select Identifiers |  | Items this feature can use. When set, item types are ignored. |
| **Item Types**<br>`itemTypes` | Choices |  | Item types this feature can use when no identifiers are set. |
| **Equipped Items Only**<br>`equippedOnly` | On/Off | Off | Only equipped items can be used. |
| **Activity Identifier**<br>`activityIdentifier` | Text |  | Use only the activity with this identifier. Leave blank to allow any matching activity. |
| **Activation Types**<br>`activationTypes` | Choices |  | Only activities with one of these activation types can be used. Leave empty to allow any. |
| **Excluded Activity Types**<br>`excludeActivityTypes` | Choices |  | Activities of these types cannot be used. |
| **Consume Resources**<br>`consumeResources` | On/Off | Off | Spend the resources the used activity consumes. |

## Used by

<details><summary>7 CPR items</summary>

[Dazzling Footwork (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Dazzling_Footwork_GjQa6ru6Ic37heZd.json), [Devastator (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Devastator_6Y9VApI7oPhzpwmW.json), [Fast Hands (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Fast_Hands_jRkveX8NK7aOSoqD.json), [Interdict Boons: Dis's Onslaught (Passive) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Interdict_Boons__Dis_s_Onslaught__Passive__ltj74A64vLUmodXk.json), [Interdict Boons: Vengeful Shot (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Interdict_Boons__Vengeful_Shot_oJ2ZJ8WNrCR8Wr0K.json), [Knock Out (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2024/Knock_Out_6qEjC3Gg9ZFj3cFK.json), [Mage Hand Legerdemain (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Mage_Hand_Legerdemain_eLCfFvRANpNd6kGv.json)

</details>
