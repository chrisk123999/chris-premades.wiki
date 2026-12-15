[Generics](../wiki/Generics) / Choice Remove Condition

# Choice Remove Condition

Prompts to remove chosen conditions from the activity's user or its target after the activity rolls. The turn end and
turn start variants also roll the activity on the owner's turn while it has one of the conditions. The condition gained
variant rolls the activity when an effect would give the owner a new listed condition, and prevents that effect when
the roll reaches the minimum roll.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| **Remove Condition Choice**<br>`choiceRemoveCondition` | activity | `activityPreTargeting`, `activityRollFinished` |
| **Remove Condition Choice on Condition Gained**<br>`conditionGainedChoiceRemoveCondition` | activity | `activityPreTargeting`, `activityRollFinished`, `actorDoCreated` |
| **Remove Condition Choice at Turn End**<br>`turnEndChoiceRemoveCondition` | activity | `activityPreTargeting`, `activityRollFinished`, `actorTurnEnd` |
| **Remove Condition Choice at Turn Start**<br>`turnStartChoiceRemoveCondition` | activity | `activityPreTargeting`, `activityRollFinished`, `actorTurnStart` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Conditions**<br>`conditions` | Choices |  | Conditions that can be removed. Choosing exhaustion lowers it by one level. |
| **Remove From**<br>`affects` | Choice | `self` | Remove conditions from the user of the activity or from its target. Choices: Self, Target. |
| **Number of Conditions**<br>`count` | Formula | `1` | Formula for how many conditions can be removed per use. @scaling reads the activity's consumption scaling. |
| **Target Chooses**<br>`targetChooses` | On/Off | Off | When removing from the target, the target's owner picks the conditions. |
| **Remove Without Prompt**<br>`autoSingle` | On/Off | Off | Skip the prompt when no more qualifying conditions are present than can be removed. |
| **Require a Condition**<br>`requireCondition` | On/Off | On | Cancel the use when the creature has none of the listed conditions. |
| **Reaction Conditions**<br>`reactionConditions` | Choices |  | Conditions the creature can end by using its reaction. Its owner is asked after the roll. |
| **Minimum Roll**<br>`minimumRoll` | Text | `0` | The activity's roll total must reach this to remove conditions from the user. The condition gained variant also needs it to prevent the condition. 0 succeeds on any roll. |
| **Prompt to Use**<br>`confirm` | On/Off | Off | Turn start and turn end only. Ask before rolling the activity. |

## Used by

<details><summary>19 CPR items</summary>

[Bewitched Effigy: Soothe (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Bewitched_Effigy__Soothe_effigySootheAura.json), [Elixir of Health (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Elixir_of_Health_5vl5yBwpX2nRhSE2.json), [Extinguish (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2024/Extinguish_Poqflqle1lcYTLq2.json), [Force Field (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Force_Field_uKoi8Bzsqil5Rz2S.json), [Guarded Mind (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Guarded_Mind_xzCdD8vpGSZss2BG.json), [Hand of Ultimate Mercy (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Hand_of_Ultimate_Mercy_pcdnT0R3fNDgK7J5.json), [I Fought, I Lived (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/I_Fought__I_Lived_mtmojbmjj4slWELp.json), [I Pierced the Illusion (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/I_Pierced_the_Illusion_R1OMU6LKKm1LiOw4.json), [I Survived to Tell the Tale (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/I_Survived_to_Tell_the_Tale_yvq4wzw6U8PRrhus.json), [Lay On Hands (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Lay_On_Hands_AAqPBBT2yEMpQygk.json), [Lesser Restoration (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Lesser_Restoration_GKXBDccsZaymufTU.json), [Magnificent Feast (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Magnificent_Feast_0pRDu3S5TRZAIUXG.json), [Physician's Touch (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Physician_s_Touch_D8xH3cXSG0HnraMP.json), [Power Word Heal (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Power_Word_Heal_iJdwzVKzGMbOuXmD.json), [Protection from Poison (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Protection_from_Poison_dKFsdqWqnHgJjQKp.json), [Self-Restoration (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Self_Restoration_qRHbllUIv9IaipYu.json), [Spirits from Beyond (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Spirits_from_Beyond_hpxUqFXkl1SmuzCc.json), [Stillness of Mind (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Stillness_of_Mind_zfysUrNCf54qrSpF.json), [Vigor of the Hill Giant: Bulwark (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Vigor_of_the_Hill_Giant__Bulwark_BESVLyASGjlk39zp.json)

</details>
