[Generics](../wiki/Generics) / Roll Bonus

# Roll Bonus

Offers a bonus formula on a d20 roll, with one variant each for attack rolls, ability checks, saving throws, skill
checks and tool checks. The bonus can be optional or always applied, and can roll an activity or item when it's used.
The attack variant can instead be offered to the owner when a nearby enemy it can see attacks, and any variant can be
offered on rolls made by other creatures within range, while the owner still has its reaction.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| **Attack Bonus**<br>`attackBonus` | effect, activity, item | `actorOptionalBonusAttack`, `actorAttackRollComplete`, `sceneOptionalBonusAttack` |
| **Check Bonus**<br>`checkBonus` | effect, activity, item | `actorOptionalBonus`, `actorPost`, `sceneOptionalBonus` |
| **Save Bonus**<br>`saveBonus` | effect, activity, item | `actorOptionalBonus`, `actorPost`, `sceneOptionalBonus` |
| **Skill Bonus**<br>`skillBonus` | effect, activity, item | `actorOptionalBonus`, `actorPost`, `sceneOptionalBonus` |
| **Tool Bonus**<br>`toolBonus` | effect, activity, item | `actorOptionalBonus`, `actorPost`, `sceneOptionalBonus` |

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
| **Activity on Failure**<br>`failActivity` | Activity |  | With Consume On Success, roll this activity with its costs when the roll fails. |
| **Consume On Success**<br>`consumeSuccessOnly` | On/Off | Off | Costs are consumed only if the roll succeeds with the bonus. |
| **Remove Effect on Use**<br>`removeEffect` | On/Off | Off | When this bonus sits on an effect, delete the effect once the bonus is used. |
| **Other Creatures Range**<br>`range` | Number | `0` | Offer the bonus to the owner, as a reaction, when another creature it can see within this many feet makes the roll. 0 offers it on the owner's own rolls. |
| **Other Creatures**<br>`disposition` | Choice | `enemy` | With Other Creatures Range, which creatures' rolls the bonus is offered on. Choices: Enemies, Allies, Any Creature. |
| **Include Owner**<br>`includeOwner` | On/Off | Off | Also offer the bonus on the owner's own rolls. |
| **Ignore Sight**<br>`ignoreSight` | On/Off | Off | Offer the bonus for creatures in range even when the owner can't see them. |
| **Blocked Conditions**<br>`blockedStatuses` | Choices |  | The bonus isn't offered while the owner has any of these conditions. |
| **Blocked at Speed 0**<br>`blockedAtZeroSpeed` | On/Off | Off | The bonus isn't offered while every speed of the owner is 0. |
| **Identifiers**<br>`identifiers` | Select Identifiers |  | Limit this feature to a list of specific items. *`attackBonus` only.* |
| **Attack Type**<br>`attackType` | Choice |  | Only attacks of this type are affected. *`attackBonus` only.* |
| **Enemy Range**<br>`enemyRange` | Number | `0` | Offer the bonus to the owner when an enemy it can see within this many feet attacks, instead of on its own attacks. *`attackBonus` only.* |
| **Automatic Effect**<br>`autoEffect` | Select Identifiers |  | The bonus applies without a prompt while the attacker has an effect from the owner with this identifier. *`attackBonus` only.* |
| **Immune Condition**<br>`immuneCondition` | Choice |  | Attackers immune to this condition are never affected. Choices: None. *`attackBonus` only.* |
| **Skills**<br>`skill` | Choices |  | Limit this bonus to a list of skills. *`skillBonus` only.* |
| **Proficient Only**<br>`proficientOnly` | On/Off | Off | Only offer this bonus on skills or tools the actor is proficient with. *`skillBonus`, `toolBonus` only.* |
| **Tools**<br>`tool` | Choices |  | Limit this bonus to a list of tools. *`toolBonus` only.* |

## Used by

<details><summary>38 CPR items</summary>

[Armor of Magical Strength Activities (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Armor_of_Magical_Strength_Activities_2m6XVJM9rDR7ZY6v.json), [Artisan's Intuition (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Artisan_s_Intuition_CvOjxBNvXdqwkrYb.json), [Blood Curse of the Eyeless (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Blood_Curse_of_the_Eyeless_fysrrB7LQdGn9iBK.json), [Bolstering Magic (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Bolstering_Magic_a5Kz0fefKrSkVKu6.json), [Built for Success (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Built_for_Success_QhVCmAUfMdqLvcxk.json), [Burst of Ingenuity (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Burst_of_Ingenuity_d6XGFTkIi491zQWp.json), [Channel Divinity: Guided Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Channel_Divinity__Guided_Strike_qWiR0aAEoCN0XwcL.json), [Cosmic Omen (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Cosmic_Omen_kde8PVLQLf0Jxyqz.json), [Cunning Intuition (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Cunning_Intuition_5ypYFqbbgnbjloL9.json), [Dark One's Own Luck (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Dark_One_s_Own_Luck_Oey02shLOkLK544M.json), [Deductive Intuition (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Deductive_Intuition_5LyEj96uejtsp1Pe.json), [Ever Hospitable (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Ever_Hospitable_NE5BbeFx76pzoZmA.json), [Gifted Scribe (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Gifted_Scribe_USuUMl3owsqY6W2C.json), [Guided Strike (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Guided_Strike_a59JAUFCZTI9eVOe.json), [Hunter's Instinct (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Hunter_s_Instinct_1TM9uQUl0T5Iy4qk.json), [Hunter's Intuition (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Hunter_s_Intuition_zIBrpe2wpASRD2vO.json), [Leadership (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Leadership_5JfJiHos5yyRBW3d.json), [Leadership (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Leadership_6WbNLVjDMSdOKcad.json), [Leadership (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Leadership_7iu3kmV0jHf2sKp1.json), [Leadership (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Leadership_86t50EEYwA57b23r.json), [Leadership (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Leadership_ZL3g5eI1Zcfw7SCk.json), [Leadership (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Leadership_m0wRMUWx4A5z5cdu.json), [Leadership (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Leadership_slR0pYzeqxcKcBey.json), [Leadership (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Leadership_vMxkzXN8sYyg1kmE.json), [Lucky Footwork (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Lucky_Footwork_TMaPMrxmARxmzTWp.json), [Maneuvers: Ambush (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Ambush_7EPOgLE1bV6sXavw.json), [Maneuvers: Commanding Presence (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Commanding_Presence_WyoHevO38GfGQaQG.json), [Maneuvers: Precision Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Precision_Attack_qgtEqDI5ExRQiJOo.json), [Maneuvers: Tactical Assessment (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Tactical_Assessment_DKd076neiqMRbqMB.json), [Medical Intuition (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Medical_Intuition_34Bqmfq2aawQHUTT.json), [Peerless Skill (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Peerless_Skill_EsMk3c24aX0tOh7j.json), [Psionic Power (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Psionic_Power_G9VqnoKOz0lLtLTF.json), [Soul Blades (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Soul_Blades_cCg70iIpQiE4X7Ut.json), [Soul Blades: Homing Strikes (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Soul_Blades__Homing_Strikes_xkFYNqu71XFvMGy9.json), [Swagger Streak (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Swagger_Streak_cULf3oliZPMLRR99.json), [Tactical Mind (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Tactical_Mind_olXkmKVRRjnls96q.json), [Warder's Intuition (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Warder_s_Intuition_szIL0LbEwIxkXL89.json), [Windwright's Intuition (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Windwright_s_Intuition_vidcIGc3q48Xr5Ny.json)

</details>
