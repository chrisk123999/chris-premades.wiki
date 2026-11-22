[Generics](../wiki/Generics) / Roll Bonus

# Roll Bonus

Offers a bonus formula on a d20 roll, with one variant each for attack rolls, ability checks, saving throws, skill
checks and tool checks. The bonus can be optional or always applied, and can roll an activity or item when it's used.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| **Attack Bonus**<br>`attackBonus` | effect, activity, item | `actorOptionalBonusAttack`, `actorAttackRollComplete` |
| **Check Bonus**<br>`checkBonus` | effect, activity, item | `actorOptionalBonus`, `actorPost` |
| **Save Bonus**<br>`saveBonus` | effect, activity, item | `actorOptionalBonus`, `actorPost` |
| **Skill Bonus**<br>`skillBonus` | effect, activity, item | `actorOptionalBonus`, `actorPost` |
| **Tool Bonus**<br>`toolBonus` | effect, activity, item | `actorOptionalBonus`, `actorPost` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Formula**<br>`bonus` | Formula |  | Formula added to the roll when this bonus is taken. |
| **Phase**<br>`phase` | Choice | `postResult` | When this bonus is offered during the roll. |
| **Abilities**<br>`ability` | Choices |  | Limit this bonus to a list of abilities. |
| **Optional**<br>`optional` | On/Off | On | Prompt before the bonus is added, rather than always adding it. |
| **Roll Activity**<br>`rollActivity` | Activity |  | Roll this activity when used. |
| **Roll Item**<br>`rollItem` | On/Off | Off | Roll this item when used. |
| **Use Activity Costs**<br>`useActivityCosts` | On/Off | Off | Only offer this bonus when its costs can be paid. |
| **Consume On Success**<br>`consumeSuccessOnly` | On/Off | Off | Costs are consumed only if the roll succeeds with the bonus. |
| **Identifiers**<br>`identifiers` | Select Identifiers |  | Limit this feature to a list of specific items. *`attackBonus` only.* |
| **Attack Type**<br>`attackType` | Choice |  | Only attacks of this type are affected. *`attackBonus` only.* |
| **Skills**<br>`skill` | Choices |  | Limit this bonus to a list of skills. *`skillBonus` only.* |
| **Proficient Only**<br>`proficientOnly` | On/Off | Off | Only offer this bonus on skills or tools the actor is proficient with. *`skillBonus`, `toolBonus` only.* |
| **Tools**<br>`tool` | Choices |  | Limit this bonus to a list of tools. *`toolBonus` only.* |

## Used by

<details><summary>15 CPR items</summary>

[Armor of Magical Strength Activities (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Armor_of_Magical_Strength_Activities_2m6XVJM9rDR7ZY6v.json), [Bolstering Magic (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Bolstering_Magic_a5Kz0fefKrSkVKu6.json), [Channel Divinity: Guided Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Channel_Divinity__Guided_Strike_qWiR0aAEoCN0XwcL.json), [Dark One's Own Luck (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Dark_One_s_Own_Luck_Oey02shLOkLK544M.json), [Guided Strike (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Guided_Strike_a59JAUFCZTI9eVOe.json), [Hunter's Instinct (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Hunter_s_Instinct_1TM9uQUl0T5Iy4qk.json), [Maneuvers: Ambush (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Ambush_7EPOgLE1bV6sXavw.json), [Maneuvers: Commanding Presence (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Commanding_Presence_WyoHevO38GfGQaQG.json), [Maneuvers: Precision Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Precision_Attack_qgtEqDI5ExRQiJOo.json), [Maneuvers: Tactical Assessment (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Tactical_Assessment_DKd076neiqMRbqMB.json), [Peerless Skill (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Peerless_Skill_EsMk3c24aX0tOh7j.json), [Psionic Power (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Psionic_Power_G9VqnoKOz0lLtLTF.json), [Soul Blades (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Soul_Blades_cCg70iIpQiE4X7Ut.json), [Soul Blades: Homing Strikes (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Soul_Blades__Homing_Strikes_xkFYNqu71XFvMGy9.json), [Tactical Mind (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Tactical_Mind_olXkmKVRRjnls96q.json)

</details>
