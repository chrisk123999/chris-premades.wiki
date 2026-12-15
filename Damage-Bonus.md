[Generics](../wiki/Generics) / Damage Bonus

# Damage Bonus

Adds a bonus formula to the actor's matching damage or healing rolls, either offered as an optional bonus or applied
automatically. Its options limit which rolls and targets qualify. Each used bonus is recorded on the workflow
property `damageBonus`, keyed by the bonus document's uuid, as `{formula, total, type, targets}`.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `damageBonus` | effect, item | `actorOptionalBonusDamage` |

## Options

### Damage

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Damage Bonus**<br>`bonus` | Formula |  | Formula rolled and added to the matching damage or healing roll. @attackMod is the ability modifier of the attack. |
| **Bonus Damage Type**<br>`bonusDamageType` | Choices |  | Damage types to offer as choices for this bonus. |
| **Apply To**<br>`applyTo` | Choice | `damage` | This bonus applies to damage, healing, or both. Choices: Healing, Damage, Any. |
| **Allow Critical**<br>`allowCritical` | On/Off | On | Critical hit rules can be applied to this bonus. |
| **Contextual**<br>`contextual` | On/Off | Off | This bonus always applies when its conditions are met, but may still prompt for damage type or target. |
| **Apply to Every Roll**<br>`everyRoll` | On/Off | Off | Add this bonus to each roll of a multi-attack rather than one of them. |
| **Max Targets**<br>`maxTargets` | Number | `0` | Limit the bonus to this many targets. 0 applies it to every target. |

### Rolls

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Attack Type**<br>`attackType` | Choice |  | Only attacks of this type are affected. |
| **Attack Modes**<br>`attackModes` | Choices |  | Only attacks made in one of these modes. Empty allows every mode. |
| **Include Thrown Ranged Attacks**<br>`thrownRanged` | On/Off | Off | Also trigger for ranged weapon attacks made with a thrown weapon. |
| **Damage Type**<br>`damageType` | Choices |  | Limit this feature by a list of dealt damage types. |
| **Healing Type**<br>`healingType` | Choices |  | Limit this feature by a list of dealt healing types. |
| **Identifiers**<br>`identifiers` | Select Identifiers |  | Limit this feature to a list of specific items. |
| **Item Properties**<br>`properties` | Choices |  | Limit this feature by any matching item property. |
| **Item Types**<br>`itemType` | Choices |  | Limit this feature to certain item types. |
| **Spell Level**<br>`spellLevel` | Choices |  | Limit this feature by spell level. |
| **Weapon Types**<br>`weaponTypes` | Choices |  | Only trigger for weapons of these types. |
| **Required Summons**<br>`requiredSummons` | Select Identifiers |  | Only trigger while the owner has a summon created by an item with one of these identifiers. |
| **Spell Classes**<br>`sourceClasses` | Text |  | Only trigger for spells from these comma-separated class identifiers. |
| **Spell School**<br>`spellSchool` | Choices |  | Limit this feature by spell school. |
| **First Spell Cast Only**<br>`firstCastOnly` | On/Off | Off | Skip sustained rolls of a spell, such as over-time damage or uses that spend no spell slot. Only the initial cast gets the bonus. |
| **Require Advantage**<br>`requireAdvantage` | On/Off | Off | Only applies when the attack roll had advantage. |
| **Exclude Own Item**<br>`excludeSelf` | On/Off | Off | Do not offer this bonus on rolls made with the item that carries it. |

### Targeting

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Require Hit**<br>`requireHit` | On/Off | Off | Only apply this bonus to targets that were hit. |
| **Attacker Range**<br>`attackerRange` | Number | `0` | Only add the bonus against targets within this many feet of the attacker. 0 ignores distance. |
| **Target Already Wounded**<br>`targetWounded` | On/Off | Off | Only apply the bonus when the target is missing hit points. |
| **Target Statuses**<br>`targetStatuses` | Choices |  | Only targets with at least one of these statuses get the bonus. |
| **Ask Without Status**<br>`askWithoutStatus` | On/Off | Off | Targets without a Target Status still qualify, but the bonus is offered as an option instead of applied. |
| **Target Grappled by Attacker**<br>`targetGrappled` | On/Off | Off | Only targets the attacker is grappling get the bonus. |
| **Ally Near Target**<br>`allyNearTarget` | Number | `0` | When above 0, only targets within this many feet of an ally of the attacker that isn't incapacitated get the bonus. |
| **Target Effects**<br>`targetEffects` | Select Identifiers |  | Only apply this bonus to targets that carry one of these effects created by the attacker. |
| **Target Creature Types**<br>`targetCreatureTypes` | Choices |  | Only apply this bonus to targets of these creature types. |

### Uses

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Use Activity Costs**<br>`useActivityCosts` | On/Off | Off | Pay the item's default costs when the bonus is used. The bonus needs a hit and is not offered when the costs cannot be paid. |
| **Roll Activity**<br>`rollActivity` | Activity |  | Roll this activity when used. |
| **Roll Item**<br>`rollItem` | On/Off | Off | Roll this item when used. |
| **Always Ask**<br>`prompt` | On/Off | Off | Offer the bonus as an optional choice instead of adding it on its own. |
| **Once Per Turn**<br>`oncePerTurn` | On/Off | Off | Limit this bonus to one use per turn. Outside combat it is always offered. |
| **Once Per Turn Per Target**<br>`oncePerTurnPerTarget` | On/Off | Off | Each creature can take this bonus once per turn. Outside combat it is always offered. |
| **Own Turn Only**<br>`ownTurn` | On/Off | Off | In combat, only offer this option on the attacker's own turn. |
| **Combat Round**<br>`combatRound` | Number | `0` | When above 0, only applies while the attacker is in combat during this round. |

## Used by

<details><summary>60 CPR items</summary>

[Agent of Order: Stasis Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Agent_of_Order__Stasis_Strike_cKI35pg9W2ZqDNA0.json), [Alchemical Savant (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Alchemical_Savant_ylOX9dNYtGvMFUWB.json), [Arcane Advantage (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Arcane_Advantage_RwMTUOvU6ehxn95W.json), [Arcane Firearm (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Arcane_Firearm_LImVVLAgEN61cySs.json), [Astral Spark (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Astral_Spark_w5hUVfqpfuFZcDcI.json), [Baleful Scion: Grasp of Avarice (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Baleful_Scion__Grasp_of_Avarice_8eXrEFpq9vJtAn87.json), [Bestow Curse (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Bestow_Curse_E3iKd6QczqJIRwJg.json), [Bite (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Bite_2VwvlEgRq0tI5Jks.json), [Blessed Strikes (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Blessed_Strikes_M53AqCdvYaIHCL3e.json), [Blood Sacrifice (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Blood_Sacrifice_RG5m7bgg8v1U0cR7.json), [Celestial Revelation (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Celestial_Revelation_6k3UuGhAPvuGCCBe.json), [Channel Divinity: Touch of Death (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Channel_Divinity__Touch_of_Death_JU0AwC1twltTJnEi.json), [Circle of Mortality (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Circle_of_Mortality_6zpQc4aSWHQxpWwW.json), [Claws (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Claws_u7zDCHk86efQ8iMn.json), [Close Combat Artillerist (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Close_Combat_Artillerist_zNeQdGD9lBTD4rGo.json), [Colossus Slayer (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Colossus_Slayer_eSAEiZPiDGhRTfc3.json), [Conjure Minor Elementals (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Conjure_Minor_Elementals_WgTOjn5iVSRy1pkh.json), [Disciple of Life (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Disciple_of_Life_kciMozW5g0pnSZOq.json), [Divine Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Divine_Strike_vUGo1L0bAft8OO3Y.json), [Down But Not Out (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Down_But_Not_Out_bXBTLbt1zm7xisj2.json), [Dragon-Touched Focus (Stirring / Chromatic) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Dragon_Touched_Focus__Stirring___Chromatic__2I9D8LvLDmyvYGoa.json), [Dread Ambusher (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Dread_Ambusher_bUzCKk5OsA1xq60k.json), [Dreadful Strikes (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Dreadful_Strikes_vAcfkUUPvHuvWq31.json), [Eldritch Invocations: Agonizing Blast (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Eldritch_Invocations__Agonizing_Blast_97VoIELpJaNCymFC.json), [Empowered Evocation (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Empowered_Evocation_TkRGJkZm6bMIg42M.json), [Enhanced Bond (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Enhanced_Bond_nVyvKJVCA7xcJvAq.json), [Fire's Burn (Fire Giant) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Fire_s_Burn__Fire_Giant__SyE6ceZo2w6Nwalq.json), [Frost's Chill(Frost Giant) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Frost_s_Chill_Frost_Giant__EOC9EXHxL1j5rVm0.json), [Genie's Vessel: Genie's Wrath (Dao) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Genie_s_Vessel__Genie_s_Wrath__Dao__KA1HMnxYkWRlEmDv.json), [Genie's Vessel: Genie's Wrath (Djinni) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Genie_s_Vessel__Genie_s_Wrath__Djinni__EaHVXWkiEw0hJ3HW.json), [Genie's Vessel: Genie's Wrath (Efreeti) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Genie_s_Vessel__Genie_s_Wrath__Efreeti__0okna0vEeeUUbxEa.json), [Genie's Vessel: Genie's Wrath (Marid) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Genie_s_Vessel__Genie_s_Wrath__Marid__fYz12VMxCJRwHDR4.json), [Giant's Might (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Giant_s_Might_u0tO9ye0zLBWC3K9.json), [Hunter's Instinct (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Hunter_s_Instinct_1TM9uQUl0T5Iy4qk.json), [Martial Advantage (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Martial_Advantage_4jipunbXvMUA5LPv.json), [Martial Advantage (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Martial_Advantage_i19uafCsQq7vPzwG.json), [Martial Advantage (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Martial_Advantage_oTP4LfIGgTm0nHdJ.json), [Necrotic Shroud (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Necrotic_Shroud_AEBHlacVE21h2jc8.json), [Potent Spellcasting (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Potent_Spellcasting_KfgzyK9wXBqb6pvN.json), [Primal Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Primal_Strike_oHu2YXhrtKVpNNCU.json), [Radiant Consumption (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Radiant_Consumption_5LSJLTRF8sRrVMgV.json), [Radiant Soul (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Radiant_Soul_eTwTG8tOW5XfKkg0.json), [Radiant Soul (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Radiant_Soul_wBj4yhBPVvFT6mxu.json), [Ray of Enfeeblement (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Ray_of_Enfeeblement_Op4z7Gk0bF85gYLJ.json), [Resolution of the Syndicate (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Resolution_of_the_Syndicate_85iExIOsoEafGVkU.json), [Scimitar (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Scimitar_OqhaK0WZR6dwhaZW.json), [Scimitar (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Scimitar_duWFx6Y3oWHrc5G8.json), [Shortbow (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Shortbow_P07RUIsXb6QkDkxj.json), [Shortbow (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Shortbow_rfwPYF40GMYAQKII.json), [Spirit Shroud (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Spirit_Shroud_lV39PQrao61fX2sS.json), [Strike of the Giants: Cloud Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Cloud_Strike_3kzG1TMjk683v2bf.json), [Strike of the Giants: Fire Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Fire_Strike_lP9Od58mxjSPYwFM.json), [Strike of the Giants: Frost Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Frost_Strike_hCMYXmlMsRAazn0a.json), [Strike of the Giants: Hill Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Hill_Strike_BN5lfqWOvlppO1Pn.json), [Strike of the Giants: Stone Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Stone_Strike_UZOs39Rtmb1csIW8.json), [Strike of the Giants: Storm Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Storm_Strike_U5CgK64iVf7sZrxZ.json), [Surprise Attack (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Surprise_Attack_FMFt8dp650PnEtPH.json), [Thrown Weapon Fighting (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Thrown_Weapon_Fighting_zQj5FdJztiQYksyk.json), [Two-Weapon Fighting (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Two_Weapon_Fighting_zyt0LjbZj0kdiTQU.json), [Wand of the Precocious Apprentice (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Wand_of_the_Precocious_Apprentice_ofWrFGDvzs3se7Cf.json)

</details>
