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
| **Spend Spell Slot**<br>`spellSlot` | On/Off | On | Spend a spell slot when the used item is a leveled spell. |

## Used by

<details><summary>19 CPR items</summary>

[Combat Wild Shape (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Combat_Wild_Shape_JFelSfRLyTQ8WAwN.json), [Dazzling Footwork (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Dazzling_Footwork_GjQa6ru6Ic37heZd.json), [Devastator (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Devastator_6Y9VApI7oPhzpwmW.json), [Fast Hands (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Fast_Hands_jRkveX8NK7aOSoqD.json), [Heavy Hitter (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Heavy_Hitter_oaR09i58b71LDVr5.json), [Improved Shadow Step (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Improved_Shadow_Step_Vxy6tm4j0bjD97kZ.json), [Improved War Magic (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Improved_War_Magic_dTBuoNI9TVhyPbjM.json), [Interdict Boons: Dis's Onslaught (Passive) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Interdict_Boons__Dis_s_Onslaught__Passive__ltj74A64vLUmodXk.json), [Interdict Boons: Vengeful Shot (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Interdict_Boons__Vengeful_Shot_oJ2ZJ8WNrCR8Wr0K.json), [Ki-Fueled Attack (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Ki_Fueled_Attack_9EufeVRzFIIXTQlF.json), [Knock Out (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2024/Knock_Out_6qEjC3Gg9ZFj3cFK.json), [Lightning Reload (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Lightning_Reload_ySTMNb8FaiYDcQFV.json), [Mage Hand Legerdemain (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Mage_Hand_Legerdemain_eLCfFvRANpNd6kGv.json), [Natural Recovery (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Natural_Recovery_VBBNj5SwPKdq9siC.json), [Opportunist (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Opportunist_SJR8EUQhXWw9RctB.json), [Rapid Repair (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Rapid_Repair_10r4RwceVjjeEewD.json), [Telekinetic Master (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Telekinetic_Master_NUwy2mFnHDYdZrwY.json), [Totemic Attunement: Tiger (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Totemic_Attunement__Tiger_QnKpJYNmu9jwWqnD.json), [War Magic (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/War_Magic_nqWVzamxBSXaicOt.json)

</details>
