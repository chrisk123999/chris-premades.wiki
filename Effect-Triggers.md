[Generics](../wiki/Generics) / Effect Triggers

# Effect Triggers

Rolls the chosen activities of the effect's origin item against the effect's owner when the effect is deleted. With
End Early on, nothing is rolled when the effect is removed before its duration or special duration ends it.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| **Activity on Effect Expiry**<br>`activityOnEffectExpiry` | effect | `created`, `deleted` |
| **Activity on Rest**<br>`activityOnRest` | effect | `created`, `actorShort`, `actorLong` |
| **Damage on Turn Start (Stacking)**<br>`damageTurnStart` | activity | `activityPreambleComplete`, `activityRollFinished` |
| **Damage on Turn Start**<br>`damageTurnStartEffect` | effect | `actorTurnStart` |
| **Die at 0 Hit Points**<br>`dieAtZeroHP` | effect, activity, item | `targetRollFinished`, `activityRollFinished`, `actorRollFinished` |
| **Reroll Save on Damage**<br>`rerollSaveOnDamage` | effect | `targetRollFinished` |
| **Time Trigger**<br>`timeTrigger` | effect | `created`, `actorTimeUpdated` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Trigger Activities**<br>`triggerActivities` | Activities |  | Activities on the effect's origin item rolled against the effect's owner. *`activityOnEffectExpiry`, `activityOnRest`, `timeTrigger` only.* |
| **Skip When Ended Early**<br>`endEarly` | On/Off | On | Nothing rolls when the effect is removed before its duration or special duration ends it. *`activityOnEffectExpiry` only.* |
| **Rests**<br>`events` | Choices | `long` | Roll the activities after these rests. Short Rest also fires after a long rest. Choices: Short Rest, Long Rest. *`activityOnRest` only.* |
| **Expire on Save**<br>`expireOnSave` | On/Off | On | The effect ends when its owner succeeds on a save from a triggered activity. *`activityOnRest`, `timeTrigger` only.* |
| **Trigger Once**<br>`triggerOnce` | On/Off | Off | The effect ends after the activities roll once. *`activityOnRest` only.* |
| **Spent Hit Dice**<br>`spentHitDice` | On/Off | Off | Only roll when the owner spent at least one Hit Die during the rest, while Trigger Once still ends the effect after the rest. *`activityOnRest` only.* |
| **Stack**<br>`stack` | On/Off | On | Each hit on an already wounded target adds another roll of the wound's hit point loss. *`damageTurnStart` only.* |
| **Excluded Creature Types**<br>`excludedTypes` | Choices |  | Creatures of these types are not wounded. *`damageTurnStart` only.* |
| **Formula**<br>`formula` | Formula |  | Hit points the effect's owner loses at the start of each of its turns. *`damageTurnStartEffect` only.* |
| **Exclude Source**<br>`excludeSource` | On/Off | Off | Damage from the creature that applied the effect doesn't allow a new save. *`rerollSaveOnDamage` only.* |
| **Save DC**<br>`saveDC` | Formula |  | Save DC of the repeat save. Empty uses the DC of the activity that applied the effect. *`rerollSaveOnDamage` only.* |
| **Advantage**<br>`advantage` | On/Off | Off | The repeat save is rolled with advantage. *`rerollSaveOnDamage` only.* |
| **Interval**<br>`interval` | Number | `24` | World time between rolls, counted from when the effect started. *`timeTrigger` only.* |
| **Interval Units**<br>`units` | Choice | `hours` | Unit of the interval. Choices: TIME.Minute.other, TIME.Hour.other, TIME.Day.other. *`timeTrigger` only.* |

## Used by

<details><summary>14 CPR items</summary>

[Bite (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Bite_CIbj5ZMnWaS6GPgi.json), [Bites (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Bites_9BbEUMHsI3xFYTwD.json), [Charm (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Charm_HnW6NCYU08YpNlhc.json), [Extract Brain (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Extract_Brain_Ui3j56pfbndmMF74.json), [Glaive (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Glaive_s7TKm9nUe5Hpf4rM.json), [Infernal Glaive (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Infernal_Glaive_FFD7DZxpA7jYDqdv.json), [Infernal Tail (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Infernal_Tail_94Sugmdl7yEulwrn.json), [Life Eater (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Life_Eater_GMIccDqxLz7hJcgg.json), [Luring Song (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Luring_Song_1UTpDQ1HHJL13B9M.json), [Petrifying Bite (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Petrifying_Bite_I5PVII6Gq957fH9L.json), [Rotting Fist (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Rotting_Fist_8AyF7wf6ZLNXItgb.json), [Song of Rest (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Song_of_Rest_XO0UAennxh1VN2R5.json), [Tail (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Tail_OGWoouC1NPoAGG2e.json), [Tasha's Hideous Laughter (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Tasha_s_Hideous_Laughter_a9VZzQtWDj5Zhymz.json)

</details>
