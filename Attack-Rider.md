[Generics](../wiki/Generics) / Attack Rider

# Attack Rider

Offers this activity as an optional damage bonus when an attack hits, then rolls the activity on the hit targets.
Its options limit which attacks offer it. Riders that share a tag can be grouped under one bonus, and the attacker
picks which of them to apply.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `attackRider` | activity | `actorOptionalBonusDamage`, `actorRollFinished`, `activityDamageRollComplete`, `sceneOptionalBonusDamage`, `sceneRollFinished` |

## Options

### Animations

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Animation**<br>`animation` | Animation | None | Played on the hit target when the rider is used. |

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Damage Bonus**<br>`bonus` | Formula |  | Extra damage added to the roll when this option is chosen. |
| **Damage Type**<br>`bonusDamageType` | Choice |  | Damage type of the extra damage. Uses the attack's damage type when empty. Choices: None. |
| **Creature Type Bonus**<br>`creatureTypeBonus` | Formula |  | Extra damage added to the bonus when every hit target is one of the Target Creature Types. |
| **Target Creature Types**<br>`targetCreatureTypes` | Choices |  | Creature types that receive the Creature Type Bonus. |
| **Tag**<br>`tag` | Text |  | Tagged options are offered as choices under the bonus that owns the tag instead of as separate bonuses. |
| **Owns Tag**<br>`ownsTag` | Text |  | Offer this bonus once, with the options carrying this tag as choices. At least one must be chosen. |
| **Limit**<br>`limit` | Formula | `1` | How many tagged options can be chosen for one damage roll. |
| **Workflow Property**<br>`workflowProperty` | Text |  | Only offer this option when an earlier bonus has set this workflow property. |
| **Identifiers**<br>`identifiers` | Select Identifiers |  | Limit this feature to a list of specific items. |
| **Excluded Identifiers**<br>`excludeIdentifiers` | Select Identifiers |  | Never offer this option on attacks with items that have one of these identifiers. |
| **Attack Type**<br>`attackType` | Choice |  | Only attacks of this type are affected. |
| **Damage Type**<br>`damageTypes` | Choices |  | Limit this feature by a list of dealt damage types. |
| **Critical Hits Only**<br>`criticalOnly` | On/Off | Off | Only offer this option on a critical hit. |
| **Single Target Only**<br>`singleTarget` | On/Off | Off | Only offer this option when the attack hits exactly one target. |
| **Automatic**<br>`automatic` | On/Off | Off | Apply this option without offering it as a choice. |
| **Weapon Types**<br>`weaponTypes` | Choices |  | Only offer this option for attacks with weapons of one of these types. |
| **Abilities**<br>`attackAbility` | Choices |  | Limit this bonus to a list of abilities. |
| **Max Size**<br>`maxSize` | Choice |  | Only offer this option when every hit target is this size or smaller. Choices: None. |
| **Sizes Above Attacker**<br>`sizeAboveUser` | Text |  | Only offer this option when every hit target is at most this many sizes larger than the attacker. Leave blank to ignore size. |
| **Attack Modes**<br>`attackModes` | Choices |  | Only offer this for attacks made in one of these attack modes. |
| **Required Items**<br>`requiredItems` | Select Identifiers |  | Only offer this option when the actor has an item with one of these identifiers. |
| **Suppressed By**<br>`suppressedBy` | Select Identifiers |  | Do not offer this option when the actor has an item with one of these identifiers. |
| **Own Turn Only**<br>`ownTurn` | On/Off | Off | In combat, only offer this option on the attacker's own turn. |
| **Match Damage Type**<br>`matchDamageType` | On/Off | Off | The bonus damage and the rider activity's damage use the type the attack dealt. |
| **Self Range as Touch**<br>`selfAsTouch` | On/Off | Off | When the activity's range is Self, roll it on the hit targets instead of the attacker. |
| **Nearby Range**<br>`riderNearbyRange` | Number | `0` | The rider activity also targets creatures within this distance of the hit target. 0 targets the hit target only. |
| **Pick One Recipient**<br>`riderPick` | On/Off | Off | Pick one creature from the hit targets and those within the nearby range to roll the activity on. |
| **Item Properties**<br>`properties` | Choices |  | Limit this feature by any matching item property. |
| **Uses per Turn**<br>`turnLimit` | Formula |  | With Once Per Turn, how many times per turn this item's riders can be used. Accepts a formula. |
| **Once Per Turn**<br>`oncePerTurn` | On/Off | Off | Offer once per turn, shared by every activity on this item. |
| **Item Flag**<br>`itemFlag` | Text |  | Only offer for attacks with items that have this flag path set. A damage type stored there is used when no damage type is set. |
| **Target Effects**<br>`targetEffects` | Select Identifiers |  | Only offer when every hit target has an effect from the owner with one of these identifiers. |
| **Summon Attacks**<br>`summonAttacks` | Select Identifiers |  | Also offer when a summon created by an item with one of these identifiers hits. |
| **Use Activity Costs**<br>`useActivityCosts` | On/Off | Off | Apply the activity's costs and scaling. Not offered when they can't be paid. |

## Notes

- Use the "actorAttackRiderLimit" called event (async) to raise how many riders sharing a tag can apply to one damage roll. Return a number, which is added to the limit.
  - Data available: tag, workflow.
- Use "actorAttackRiderUsed" (async) to respond after a rider activity is rolled.
  - Data available: activity, riderWorkflow, targets, workflow.

## Used by

<details><summary>53 CPR items</summary>

["Cantrips" (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/_Cantrips__XgAKqonHkBya8otv.json), [Arcane Armor: Infiltrator Model (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Arcane_Armor__Infiltrator_Model_iYBRNkNIoZ8ly3SD.json), [Arcane Jolt (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Arcane_Jolt_Lc05hB9drkXEY3QY.json), [Armor Model (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Armor_Model_MndNHs8vGduZUuTb.json), [Banishing Smite (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Banishing_Smite_AqrisuprlAAiHdJW.json), [Blinding Smite (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Blinding_Smite_Zz7Xj9mjog401VND.json), [Blood Curse of the Marked (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Blood_Curse_of_the_Marked_5l6DEcH42GrNS1uE.json), [Brand of Castigation (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Brand_of_Castigation_AOGkh1rNRbxojjVH.json), [Combat Mastery: Brutal (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Combat_Mastery__Brutal_lcoXLOSwgdZ3KQkY.json), [Combat Mastery: Lissome (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Combat_Mastery__Lissome_pKUO5VQ1g7zfOY4b.json), [Crimson Rite: Rite of the Dawn (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Crimson_Rite__Rite_of_the_Dawn_ahocCk8Wl0dg73Ny.json), [Cunning Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Cunning_Strike_DxF2Sv4IKV8iPR7c.json), [Debilitating Barrage (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Debilitating_Barrage_Rl1fFUPkQRRcr1py.json), [Devious Strikes (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Devious_Strikes_GKt1tuFp7iXbQNdO.json), [Divine Smite (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Divine_Smite_HRdgTlmeuTclVROE.json), [Elemental Epitome (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Epitome_E1SgXHMI1cSDsEUX.json), [Envenom Weapons (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Envenom_Weapons_YJQKPZHo4D4watXz.json), [Extort Truth (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Extort_Truth_41PnumtWZ7y5mgEg.json), [Extract Aspects (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Extract_Aspects_mmH3QAkx9kO1pn4G.json), [Fire Rune (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Fire_Rune_TGQFHJlgMdQ4p9eh.json), [Force Gauntlet (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Force_Gauntlet_GlH6ZqNuXPi0aOOP.json), [Grappler (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Grappler_RHBkxmZdGXlGkxSk.json), [Hail of Thorns (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Hail_of_Thorns_NaRpk5mRWUr2koZy.json), [Heavy Hitter (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Heavy_Hitter_oaR09i58b71LDVr5.json), [K.O. (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/K_O__CuAFEzU6S578VcB5.json), [Maneuvers: Disarming Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Disarming_Attack_0DeiL5WDLqkOzRqc.json), [Maneuvers: Distracting Strike (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Distracting_Strike_GB0HEVvYP0AZH5aV.json), [Maneuvers: Goading Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Goading_Attack_1wCx1y2HFuqo64Ct.json), [Maneuvers: Grappling Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Maneuvers__Grappling_Strike_ZbkieVs1IvN751kl.json), [Maneuvers: Maneuvering Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Maneuvering_Attack_NkuKl5tNRutdzHHv.json), [Maneuvers: Menacing Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Menacing_Attack_Y7EgVZMOXSmSIt83.json), [Maneuvers: Mortal Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Mortal_Strike_TgeTJJXU0uoU4mxr.json), [Maneuvers: Pushing Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Pushing_Attack_tZ0E6XYmPNimmVLk.json), [Maneuvers: Sweeping Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Sweeping_Attack_Ug7CFFmZpvd8f8bw.json), [Maneuvers: Trip Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Trip_Attack_CaTfGxVOTtY8Fzky.json), [Martial Adept (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Martial_Adept_nFYlgziwhR7ulQD9.json), [Perfected Armor (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Perfected_Armor_OL865qLyHMRVOVYH.json), [Rend Mind (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Rend_Mind_jRJXXHJkULfwSz8x.json), [Sanguine Mastery (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Sanguine_Mastery_Z6exvaWkk84OeYnN.json), [School of Hard Knocks (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/School_of_Hard_Knocks_ELeiCNIBusIF51q8.json), [Searing Smite (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Searing_Smite_3gaZzwNC57xmEO6K.json), [Shining Smite (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Shining_Smite_4N3giP0alIZDP5U7.json), [Slasher (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Slasher_iEH0oUArL9Bosb4s.json), [Special Moves: Uppercut (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Special_Moves__Uppercut_flqPLLoRm7rDLHvH.json), [Staggering Smite (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Staggering_Smite_pWhk7JxUZQJWJpkk.json), [Superior Technique (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Superior_Technique_eYOjjCWjGOtCwOIL.json), [Superiority Dice (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Superiority_Dice_gimpFDwt0CoNXhQc.json), [Supreme Sneak (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Supreme_Sneak_GSQ9Du2VK5181Q47.json), [Tavern Brawler (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Tavern_Brawler_mvOXJSKGqf7vGSwF.json), [Terrorizing Force (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Terrorizing_Force_hKX6vyT5XlMIOXAE.json), [Thunderous Smite (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Thunderous_Smite_vpUJ0FpXiaJfKzX1.json), [Wilting Smite (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Wilting_Smite_IFEjs0FoNFS13Moh.json), [Wrathful Smite (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Wrathful_Smite_yqZqt2OBh48dR7Jf.json)

</details>
