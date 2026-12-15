[Generics](../wiki/Generics) / Jump Modifier

# Jump Modifier

Changes the distance of the Jump action's jumps while the creature has this item or active effect.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `jumpModifier` | effect, item | `actorJump` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Jump Types**<br>`jumpTypes` | Choices |  | Jumps the modifier applies to. None selected applies to every jump. Choices: Long Jump, Running High Jump, Standing High Jump. |
| **Ability**<br>`ability` | Choice |  | Ability that sets the jump distance instead of Strength. Choices: Strength. |
| **Multiplier**<br>`multiplier` | Number | `1` | Number the jump distance is multiplied by. |
| **Bonus**<br>`bonus` | Formula |  | Feet added to the jump distance. |
| **Distance**<br>`distance` | Number | `0` | Feet the jump covers, replacing its normal distance. 0 keeps the normal distance. |
| **Once Per Turn**<br>`oncePerTurn` | On/Off | Off | In combat, the modifier applies to one jump on each of the creature's turns. |

## Used by

<details><summary>5 CPR items</summary>

[Boots of Striding and Springing (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Boots_of_Striding_and_Springing_H9DEME9ClVkRR6Z7.json), [Jump (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Jump_L8a5yZBOrokC8wkA.json), [Remarkable Athlete (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Remarkable_Athlete_4Grmi74zzns8o10S.json), [Second-Story Work (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Second_Story_Work_yxEf6So8r5EGstPF.json), [Standing Leap (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Standing_Leap_riZTs0WbqtjcVPmK.json)

</details>
