[Generics](../wiki/Generics) / Use on Event

# Use on Event

Uses the activity after a rest, at the start or end of its owner's turn, on initiative, after its owner uses another
item, when a nearby creature ends its turn, or after its owner takes damage. Nothing happens when the activity's costs cannot be paid. Turn events
skip an incapacitated owner unless While Incapacitated is set.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `useOnEvent` | activity | `actorShort`, `actorLong`, `actorRollFinished`, `targetRollFinished`, `actorTurnStart`, `actorTurnEnd`, `nearbyTurnEnd`, `actorPreInitiative` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Events**<br>`events` | Choices |  | Use this activity after these events. Short Rest also fires after a long rest. Choices: Short Rest, Long Rest, Start of Turn, End of Turn, Item Used, Initiative, Nearby Creature Turn End, Owner Takes Damage. |
| **Recovery Condition**<br>`poolCondition` | Choice |  | Only use this activity when the items whose uses it recovers are in this state. Choices: None, All Empty, Any Spent. |
| **Hit Point Condition**<br>`hpCondition` | Choice |  | Only use this activity when the owner has at least 1 hit point and is bloodied. Choices: None, Bloodied. |
| **While Incapacitated**<br>`whileIncapacitated` | On/Off | Off | Turn events still fire while the owner is incapacitated. |
| **Identifiers**<br>`identifiers` | Select Identifiers |  | Item Used only. The owner used an item with one of these identifiers. |
| **Activity Identifiers**<br>`activityIdentifiers` | Select Identifiers |  | Item Used only. The used activity has one of these identifiers. |
| **Activation Types**<br>`activationTypes` | Choices |  | Item Used only. The used activity has one of these activation types. |
| **Own Turn Only**<br>`ownTurn` | On/Off | Off | Item Used only. In combat, only fires on the owner's own turn. |
| **Consumed Items**<br>`consumedItems` | Select Identifiers |  | Item Used only. The used activity spends uses of an item with one of these identifiers. |
| **Required Effects**<br>`requiredEffects` | Select Identifiers |  | Only fires while the owner has an effect with one of these identifiers. |
| **Range**<br>`range` | Number | `0` | Nearby Creature Turn End only. Only creatures within this many feet of the owner trigger it. |
| **Target Creatures in Range**<br>`areaTargets` | On/Off | Off | Turn start and turn end use the activity on every creature within Range of the owner, filtered by Disposition. |
| **Disposition**<br>`disposition` | Choice | `any` | Nearby Creature Turn End only. Which creatures' turn ends trigger it. Choices: Any Creature, Enemies, Allies. |
| **Must See Creature**<br>`canSee` | On/Off | Off | Nearby Creature Turn End only. The owner must see the creature. |
| **Requires Reaction**<br>`requireReaction` | On/Off | Off | Nearby Creature Turn End only. Skip once the owner's reaction is used. |
| **Target Grappled Creatures**<br>`targetGrappled` | On/Off | Off | Turn events only. Use this activity on the creatures the owner is grappling. Skipped when there are none. |
| **Use on the Same Targets**<br>`sameTargets` | On/Off | Off | Item Used only. Use this activity on the used activity's targets. |
| **Prompt to Use**<br>`confirm` | On/Off | Off | Ask the owner before the activity is used. |

## Used by

<details><summary>30 CPR items</summary>

[Adventurer's Atlas (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Adventurer_s_Atlas_c23cwFq0WApxzo4P.json), [Ascendant Aspect (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Ascendant_Aspect_PAp4YG6yohnEPOjI.json), [Bloodied But Unbowed (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Bloodied_But_Unbowed_MgK91CX2vI65QOQB.json), [Cartomancer: Hidden Ace - Imbue Card (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Cartomancer__Hidden_Ace___Imbue_Card_UEjN0mYb2hkxSiRk.json), [Celestial Revelation (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Celestial_Revelation_6k3UuGhAPvuGCCBe.json), [Charger (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Charger_NdaARS9tOSFqXmz2.json), [Death's Friend (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Death_s_Friend_6d9uWN0o0QFvU9Oh.json), [Elemental Epitome (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Epitome_E1SgXHMI1cSDsEUX.json), [Experimental Elixir (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Experimental_Elixir_Pd1PlEXUnrID2Cyo.json), [Fire Aura (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Fire_Aura_BWRPB3mzEPlWIS0P.json), [Groundwork (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Groundwork_NYHCXfqNVAc2tzRn.json), [Group Recovery (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Group_Recovery_cpmSMwMtPn7rr2q5.json), [Heroic Warrior (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Heroic_Warrior_AI3PBh0JFTIHJQvI.json), [Ki-Fueled Attack (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Ki_Fueled_Attack_9EufeVRzFIIXTQlF.json), [Peak Physical Condition (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Peak_Physical_Condition_emnaN8CP5QeG2DMV.json), [Planar Wanderer: Planar Adaptation (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Planar_Wanderer__Planar_Adaptation_tnKromhjApRdeaU5.json), [Radiant Consumption (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Radiant_Consumption_5LSJLTRF8sRrVMgV.json), [Rallying Surge (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Rallying_Surge_Efjc4F9pzZezM1LA.json), [Resolution of the Syndicate (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Resolution_of_the_Syndicate_85iExIOsoEafGVkU.json), [Resourceful (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Resourceful_rnFc3lqDNzVzInAb.json), [Shifting: Swiftstride (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Shifting__Swiftstride_xgDqJNjImmTf2f9R.json), [Soul of Artifice (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Soul_of_Artifice_I5bce8uu655QHdTY.json), [Stone Rune (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Stone_Rune_2MFhq9UsWqAh50BI.json), [Survivor (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Survivor_NoPlAzOZEYWIAnjE.json), [Team Tactics (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Team_Tactics_x6ObChKFA8JISrNY.json), [Vampire's Plaything (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Vampire_s_Plaything_9ZHHgaUCwie4roxa.json), [Whispering Aura (Mind Flayer Only) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Whispering_Aura__Mind_Flayer_Only__WHiMmnT8JeU1fmrp.json), [Whispers of the Dead (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Whispers_of_the_Dead_6bamCENAFkBEMqUs.json), [Wicker Token (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Wicker_Token_i55bQIF2LnwFS02u.json), [Wings Unfurled (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Wings_Unfurled_dvMfsJACpWWAup7s.json)

</details>
