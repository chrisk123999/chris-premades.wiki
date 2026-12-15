# Generics

Generic macros are configurable automations that any item, activity or effect can use. Each one is set up per document in the CAT medkit.

## Animations

| Generic | Description | Bound on |
| --- | --- | --- |
| [Sound Effects](../wiki/Sound-Effects)<br>`soundEffects` | Plays chosen sounds when the item is used, when its attack is rolled, when the attack hits, misses or crits, and when its damage is rolled. | item |
| [Spell Animation](../wiki/Spell-Animation)<br>`spellAnimation` | Plays an animation at each target and an animation over the placed area once the item's roll finishes. | item |
| [Weapon Animation](../wiki/Weapon-Animation)<br>`weaponAnimation` | Plays an attack animation from the attacker to each target after the attack roll, or after the saves for a weapon's save activity such as a cone or burst of fire. | item |

## Behavior

| Generic | Description | Bound on |
| --- | --- | --- |
| [Roll Bonus](../wiki/Roll-Bonus)<br>Attack Bonus: `attackBonus`<br>Check Bonus: `checkBonus`<br>Save Bonus: `saveBonus`<br>Skill Bonus: `skillBonus`<br>Tool Bonus: `toolBonus` | Offers a bonus formula on a d20 roll, with one variant each for attack rolls, ability checks, saving throws, skill checks and tool checks. | effect, activity, item |
| [Reroll With Bonus](../wiki/Reroll-With-Bonus)<br>Reroll Check with Bonus: `rerollCheckWithBonus`<br>Reroll Save with Bonus: `rerollSaveWithBonus`<br>Reroll Skill with Bonus: `rerollSkillWithBonus`<br>Reroll Tool with Bonus: `rerollToolWithBonus` | Rerolls a d20 roll with an added bonus and keeps the new result, with one variant each for ability checks, saving throws, skill checks and tool checks. | item |

## Conditions

| Generic | Description | Bound on |
| --- | --- | --- |
| [Attacker Save](../wiki/Attacker-Save)<br>`attackerSave` | When a creature of the chosen types attacks the effect's bearer, it rolls the save activity first. | effect |
| [Choice Remove Condition](../wiki/Choice-Remove-Condition)<br>Remove Condition Choice: `choiceRemoveCondition`<br>Remove Condition Choice on Condition Gained: `conditionGainedChoiceRemoveCondition`<br>Remove Condition Choice at Turn End: `turnEndChoiceRemoveCondition`<br>Remove Condition Choice at Turn Start: `turnStartChoiceRemoveCondition` | Prompts to remove chosen conditions from the activity's user or its target after the activity rolls. | activity |
| [Creature Condition Immunity](../wiki/Creature-Condition-Immunity)<br>`creatureConditionImmunity` | The effect's bearer automatically succeeds on saves against activities of creatures of the chosen types that would apply one of the chosen conditions. | effect |
| [Effect Immunity](../wiki/Effect-Immunity)<br>`effectImmunity` | Skips targets that already have an effect from this item, or only the immunity effect with Skip Affected off. | activity |
| [Engulf](../wiki/Engulf)<br>Engulf: `engulf`<br>Engulf Escape: `engulfEscape` | Engulfs each target the activity hits, or each target when it has no attack, by copying the chosen effect onto it. | activity |
| [Grapple](../wiki/Grapple)<br>Grapple: `grapple`<br>Grapple on Hit: `grappleOnHit` | Attempts to grapple each target before the activity rolls. | activity |
| [Prone on Fail](../wiki/Prone-on-Fail)<br>`proneOnFail` | Knocks prone each target that fails the activity's save. | activity |
| [Prone on Hit](../wiki/Prone-on-Hit)<br>`proneOnHit` | Knocks prone each target the activity hits. | activity |
| [Source Save Disadvantage](../wiki/Source-Save-Disadvantage)<br>`sourceSaveDisadvantage` | The effect's bearer has disadvantage on its next save against a spell from the creature that applied the effect. | effect |
| [Suffocate](../wiki/Suffocate)<br>`suffocate` | Starts Holding Breath on each target that has the chosen effect from this item after the activity rolls. | activity |
| [Transform](../wiki/Transform)<br>`transform` | Copies the chosen effect onto each target the activity hits, or each target when it has no attack. | activity |
| [Zero HPOn Fail](../wiki/Zero-HPOn-Fail)<br>`zeroHPOnFail` | Drops each target that fails the activity's save to 0 hit points. | activity |

## Damage

| Generic | Description | Bound on |
| --- | --- | --- |
| [Attack Rider](../wiki/Attack-Rider)<br>`attackRider` | Offers this activity as an optional damage bonus when an attack hits, then rolls the activity on the hit targets. | activity |
| [Blade Spell](../wiki/Blade-Spell)<br>`bladeSpell` | Makes an attack with one of the caster's equipped weapons against a single target, then applies effects and activities to the hit target and to chosen creatures near it. | item |
| [Damage Bonus](../wiki/Damage-Bonus)<br>`damageBonus` | Adds a bonus formula to the actor's matching damage or healing rolls, either offered as an optional bonus or applied automatically. | effect, item |
| [Falling Attack](../wiki/Falling-Attack)<br>`fallingAttack` | The user falls onto its target, using the rule for falling onto a creature unless a stat block option is set. | activity |
| [Modify Next Damage](../wiki/Modify-Next-Damage)<br>`modifyNextDamage` | Maximizes or doubles the next damage roll made by the actor that has this effect, or the next damage roll that hits it. | effect |
| [Movement Bonus Activity](../wiki/Movement-Bonus-Activity)<br>`movementBonusActivity` | After a straight-line move toward the target, a hit adds bonus damage and rolls follow-up activities, then offers the Follow-Up Item against a prone target. | activity |
| [Negate Damage from Effect](../wiki/Negate-Damage-from-Effect)<br>`negateDamageFromEffect` | Negates the item's damage to each target that has an effect with one of the chosen identifiers. | item |
| [Next Hit Rider](../wiki/Next-Hit-Rider)<br>`nextHitRider` | Adds bonus damage to the actor's next hit, then rolls a rider activity from the origin spell on the target and removes the effect. | effect |
| [Reduce Damage Taken](../wiki/Reduce-Damage-Taken)<br>`reduceDamageTaken` | Rolls an activity to reduce damage taken by the owner, or by creatures near it, when a hit deals damage. | item |
| [Reflect on Hit](../wiki/Reflect-on-Hit)<br>`reflectOnHit` | Rolls an activity against each creature that hits the effect's bearer with an attack, before the attack's damage is applied. | effect |
| [Select Damage Type](../wiki/Select-Damage-Type)<br>`selectDamageType` | Prompts for a damage type and applies it to every damage roll of the item. | effect, item |
| [Self Damage](../wiki/Self-Damage)<br>`selfDamage` | The user loses hit points when the activity is used, once its targets are chosen. | activity |

## Mechanics

| Generic | Description | Bound on |
| --- | --- | --- |
| [Ability Drain](../wiki/Ability-Drain)<br>`abilityDrain` | Lowers an ability score of each hit target, or each target that fails the save, by a rolled amount. | activity |
| [Effect Triggers](../wiki/Effect-Triggers)<br>Activity on Effect Expiry: `activityOnEffectExpiry`<br>Activity on Rest: `activityOnRest`<br>Damage on Turn Start (Stacking): `damageTurnStart`<br>Damage on Turn Start: `damageTurnStartEffect`<br>Die at 0 Hit Points: `dieAtZeroHP`<br>Reroll Save on Damage: `rerollSaveOnDamage`<br>Time Trigger: `timeTrigger` | Rolls the chosen activities of the effect's origin item against the effect's owner when the effect is deleted. | effect, activity, item |
| [Banish](../wiki/Banish)<br>`banish` | Hides the affected actor's tokens while the effect exists and reveals them when it is deleted. | effect |
| [Berserk](../wiki/Berserk)<br>`berserk` | At the start of its owner's turn, rolls the item's activity while the owner is at or below the hit point threshold or Bloodied. | item |
| [Breathing](../wiki/Breathing)<br>`breathing` | Lets the creature that has this item or active effect breathe water, or not need to breathe at all. | effect, item |
| [Condition Auto Save](../wiki/Condition-Auto-Save)<br>`conditionAutoSave` | Makes the actor automatically succeed on saving throws against activities that apply one of the chosen conditions, or against activities with one of the chosen identifiers. | item |
| [End if Unaffected](../wiki/End-if-Unaffected)<br>`endIfUnaffected` | Ends the caster's concentration on this item when a use leaves no creature affected. | item, activity |
| [End On Incapacitated](../wiki/End-On-Incapacitated)<br>`endOnIncapacitated` | Ends the effects this activity applied when its user becomes incapacitated. | activity |
| [Environment](../wiki/Environment)<br>`environment` | Applies environment effects to tokens in this scene, level or region, and removes them once the token is in no matching area. | scene, level, region |
| [Failed By Amount](../wiki/Failed-By-Amount)<br>`failedByAmount` | Rolls the trigger activities against each target that failed the activity's save by at least the configured amount. | activity |
| [Feat Ability](../wiki/Feat-Ability)<br>`featAbility` | Uses the ability chosen in a feat's Ability Score Improvement for the item's save DCs, attack rolls and cast spells. | item |
| [Firearm](../wiki/Firearm)<br>`firearm` | Applies firearm rules and the explosive, recoil and blaring weapon properties to the weapon. | item |
| [Gaze](../wiki/Gaze)<br>`gaze` | Rolls the item's save activity against an enemy that starts its turn within range while it and the owner can see each other. | item |
| [Grant Spells](../wiki/Grant-Spells)<br>`grantSpells` | Grants the listed spells, always prepared, up to the owner's level in the chosen class. | activity, item |
| [Granted Action](../wiki/Granted-Action)<br>`grantedAction` | Uses one of the chosen generic actions instead of this activity, with the action's activation changed to this activity's or the configured one. | activity |
| [Grapple Attack Advantage](../wiki/Grapple-Attack-Advantage)<br>`grappleAttackAdvantage` | Grants advantage on attack rolls when every target is grappled by the attacker. | effect, item |
| [Grapple Size Bonus](../wiki/Grapple-Size-Bonus)<br>`grappleSizeBonus` | Counts the actor as larger when checking which creatures it can grapple or shove. | effect, item |
| [Hide](../wiki/Hide)<br>`hide` | Gives the user the Hiding status once the check finishes, unless the check failed. | activity |
| [Ignore Cover](../wiki/Ignore-Cover)<br>`ignoreCover` | Lets the actor's single-target attacks ignore cover up to the chosen level by adding an attack bonus equal to the target's cover bonus. | effect, item |
| [Immune Auto Succeed](../wiki/Immune-Auto-Succeed)<br>`immuneAutoSucceed` | Targets immune to a condition this activity applies automatically succeed on its check or save. | activity |
| [Inherit Cast Level](../wiki/Inherit-Cast-Level)<br>`inheritCastLevel` | Uses a follow-up activity at the level its concentration spell was cast at and skips the configuration dialog. | activity |
| [Item Enchantment](../wiki/Item-Enchantment)<br>`itemEnchantment` | Enchants another item on the actor with the changes of one of this item's effects when this item is added. | item |
| [Jump Modifier](../wiki/Jump-Modifier)<br>`jumpModifier` | Changes the distance of the Jump action's jumps while the creature has this item or active effect. | effect, item |
| [Language Choice](../wiki/Language-Choice)<br>`languageChoice` | Prompts for languages the actor doesn't know and grants the chosen ones with an effect on the actor. | activity |
| [Lifesteal](../wiki/Lifesteal)<br>`lifesteal` | Heals the attacker by the damage of the chosen types that the activity's targets take, up to the hit points each target actually lost. | activity |
| [Move Targets](../wiki/Move-Targets)<br>`moveTargets` | Lets each target of the activity, or its user, move once the roll finishes, without provoking opportunity attacks. | activity |
| [Pack Tactics](../wiki/Pack-Tactics)<br>`packTactics` | Grants advantage on attack rolls against a target that is near one of the attacker's allies. | effect, activity, item |
| [Prevent Death](../wiki/Prevent-Death)<br>`preventDeath` | Offers to use this item when a hit would drop a creature from above 0 hit points to 0, and keeps it above 0 instead. | item |
| [Proficiency Choice](../wiki/Proficiency-Choice)<br>`proficiencyChoice` | Prompts for a skill, tool, weapon or saving throw for each target once the roll finishes, then applies an effect built around the choice. | activity |
| [Reduce Max HP](../wiki/Reduce-Max-HP)<br>`reduceMaxHP` | Reduces the hit point maximum of the activity's targets by the damage dealt or by a rolled formula, once at least one target is hit. | activity |
| [Regeneration](../wiki/Regeneration)<br>`regeneration` | Rolls the item's healing activity at the start of its owner's turn unless the owner is at full hit points or immune to healing. | item |
| [Require Effect](../wiki/Require-Effect)<br>`requireEffect` | Cancels the activity unless its user has an effect with one of the listed identifiers or is concentrating on one of the listed spells. | activity |
| [Require Tools](../wiki/Require-Tools)<br>`requireTools` | Cancels the activity, and spells cast through it, unless the user has one of the listed tools. | activity |
| [Roll for Activity](../wiki/Roll-for-Activity)<br>`rollForActivity` | Rolls the other activities of the item whose names contain the activity's utility roll total, against the same targets. | activity |
| [Rolled Duration](../wiki/Rolled-Duration)<br>`rolledDuration` | Rolls the effect's duration when the effect is created and posts the roll to chat. | effect |
| [Save to End When Far](../wiki/Save-to-End-When-Far)<br>`saveToEndWhenFar` | Rolls a save activity from the effect's source item against the affected creature when it ends its turn far from the source. | effect |
| [Skip Concentration](../wiki/Skip-Concentration)<br>`skipConcentration` | Grants automatic success on concentration checks triggered by item rolls when the configured conditions are met. | effect, activity, item |
| [Spell Turning](../wiki/Spell-Turning)<br>`spellTurning` | Gives the owner advantage on saves against single-target spells. | item |
| [Unhide Activities](../wiki/Unhide-Activities)<br>`unhideActivities` | Unhides activities on the effect's origin item while the effect exists. | effect |
| [Willing Fail](../wiki/Willing-Fail)<br>`willingFail` | Lets each non-hostile target that succeeds on the activity's save choose to fail it instead. | activity |

## Movement

| Generic | Description | Bound on |
| --- | --- | --- |
| [Move Region](../wiki/Move-Region)<br>`moveRegion` | Moves the region an earlier activity placed to the area this activity places, then deletes the new area. | activity |
| [Movement Animation](../wiki/Movement-Animation)<br>`movementAnimation` | After the activity is used, prompts for locations within range and moves the user's token through them. | activity |
| [Forced Movement](../wiki/Forced-Movement)<br>Pull on Fail: `pullOnFail`<br>Pull on Hit: `pullOnHit`<br>Push on Fail: `pushOnFail`<br>Push on Hit: `pushOnHit` | Pushes targets away from the user or pulls them toward it once the roll finishes. | activity |
| [Teleport](../wiki/Teleport)<br>`teleport` | Teleports the user, every target or the targets that failed their save once the activity's roll finishes, or swaps the user with a target. | activity |

## Rolls

| Generic | Description | Bound on |
| --- | --- | --- |
| [Attack Disadvantage](../wiki/Attack-Disadvantage)<br>`attackDisadvantage` | Gives the creature with this effect disadvantage on attack rolls, either against the effect's source or against anyone else. | effect |
| [Roll Modifier](../wiki/Roll-Modifier)<br>Check Modifier: `checkModifier`<br>Save Modifier: `saveModifier`<br>Skill Modifier: `skillModifier`<br>Tool Modifier: `toolModifier` | Adds dice modifiers to the d20 of a roll, with one variant each for ability checks, saving throws, skill checks and tool checks. | effect, item |
| [Contested Check](../wiki/Contested-Check)<br>`contestedCheck` | Rolls a skill or ability check for the user and sets the activity's check DC to the result, so targets contest it with the activity's own check. | activity |
| [Context Advantage](../wiki/Context-Advantage)<br>`contextAdvantage` | Offers advantage as a roll option on the chosen ability checks, saving throws, skill checks and tool checks. | effect, item |
| [Heroic Inspiration](../wiki/Heroic-Inspiration)<br>`heroicInspiration` | Gives Heroic Inspiration to the activity's user or its targets. | activity |
| [Hit Dice Formula](../wiki/Hit-Dice-Formula)<br>`hitDice` | Modifies the hit dice formula. | effect, item |
| [Sunlight Sensitivity](../wiki/Sunlight-Sensitivity)<br>`sunlightSensitivity` | Gives disadvantage on attacks and the chosen checks and saves while the owner's token stands in the chosen light, and lowers the covered passive scores by 5. | effect, item |

## Summons

| Generic | Description | Bound on |
| --- | --- | --- |
| [Summon Modifier](../wiki/Summon-Modifier)<br>`summonModifier` | Adds an effect, items, hit points per hit die or the magical property on damaging items to summons as they are created. | item |
| [Touch Delivery](../wiki/Touch-Delivery)<br>`touchDelivery` | Delivers the actor's next touch spell through one of their summons, spending that summon's reaction. | activity |

## Targeting

| Generic | Description | Bound on |
| --- | --- | --- |
| [Additional Targets](../wiki/Additional-Targets)<br>`additionalTargets` | Prompts to add nearby tokens as extra targets when an item matching certain criteria is used. | item |
| [Aura Designation](../wiki/Aura-Designation)<br>`auraDesignation` | When the spell's first activity is used, prompts the caster for creatures its aura leaves unaffected. | item |
| [Extra Attack](../wiki/Extra-Attack)<br>`extraAttack` | After the activity is used, splits a number of attacks with another item on the actor among enemies within that item's range. | activity |
| [Multi Single Target](../wiki/Multi-Single-Target)<br>`multiSingleTarget` | Splits a rolled number of single-target attacks among the activity's targets and rolls the attack activity once per attack. | item |
| [Redirect Attack](../wiki/Redirect-Attack)<br>`redirectAttack` | Offers to redirect an attack against the item's owner to another nearby creature by using the item. | item |
| [Target Creature Types](../wiki/Target-Creature-Types)<br>`targetCreatureTypes` | Removes targets that fail the configured filters before the activity rolls, such as creature type, size or challenge rating. | activity, item |

## Uses

| Generic | Description | Bound on |
| --- | --- | --- |
| [Item Recovery](../wiki/Item-Recovery)<br>`itemRecovery` | Gives another item on the actor an extra uses recovery entry through an enchantment. | item |
| [Restore Uses](../wiki/Restore-Uses)<br>`restoreUses` | Controls when this item's restore activity can be used, and offers to run it when another activity needs a use and none remain. | item |
| [Special Item Use](../wiki/Special-Item-Use)<br>`specialItemUse` | Uses an activity from another of the user's items on the same targets once the roll finishes. | activity |
| [Stored Item](../wiki/Stored-Item)<br>`storedItem` | When the item is used, creates the item or creatures it stores, such as the contents of a patch or card. | item |
| [Use on Death](../wiki/Use-on-Death)<br>`useOnDeath` | Uses this item when its owner gains one of the chosen statuses. | item |
| [Use on Event](../wiki/Use-on-Event)<br>`useOnEvent` | Uses the activity after a rest, at the start or end of its owner's turn, on initiative, after its owner uses another item, when a nearby creature ends its turn, or after its owner takes damage, optionally at least Damage Threshold without dropping to 0 hit points. | activity |

## Utility

| Generic | Description | Bound on |
| --- | --- | --- |
| [Action Dismissal](../wiki/Action-Dismissal)<br>`actionDismissal` | Deletes the item once it is used. | item |
| [Choose Automation Variant](../wiki/Choose-Automation-Variant)<br>`chooseAutomationVariant` | Some features offer a one-time choice of several different abilities, but content modules provide the item under one identifier. | item |
| [Remove DDBI Extras](../wiki/Remove-DDBI-Extras)<br>`removeDDBIExtras` | Deletes items from the specified list of identifiers when the attached item is munched, catkitted or added to a character. | item |
| [Remove Region](../wiki/Remove-Region)<br>`removeRegion` | Deletes the effect at the next turn change in combat. | effect |
| [Skill Ability](../wiki/Skill-Ability)<br>`skillAbility` | Checks with the selected skills use whichever selected ability gives the highest modifier, counting ability check bonuses. | item |
| [Spell Slot Recovery](../wiki/Spell-Slot-Recovery)<br>`spellSlotRecovery` | Lets the user pick expended spell slots to recover once the activity's roll finishes, up to a total number of slot levels and no higher than a maximum slot level. | activity |
| [Unique Effect](../wiki/Unique-Effect)<br>`uniqueEffect` | Removes other effects with this effect's identifier when it is created. | effect |
