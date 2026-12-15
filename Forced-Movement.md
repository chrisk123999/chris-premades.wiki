[Generics](../wiki/Generics) / Forced Movement

# Forced Movement

Pushes targets away from the user or pulls them toward it once the roll finishes. There is one variant each for
pushing or pulling targets that failed the save, and for pushing or pulling targets that were hit. Each target slides
in a straight line as forced movement. On an attack activity, the failed-save variants only move targets it hit.
Nothing happens when the activity is used without a token.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| **Pull on Fail**<br>`pullOnFail` | activity | `activityRollFinished` |
| **Pull on Hit**<br>`pullOnHit` | activity | `activityRollFinished` |
| **Push on Fail**<br>`pushOnFail` | activity | `activityRollFinished` |
| **Push on Hit**<br>`pushOnHit` | activity | `activityRollFinished` |

## Options

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Distance**<br>`distance` | Formula | `5` | Maximum distance moved, in feet. Accepts a formula, rolled once per use. |
| **Choose Distance**<br>`choose` | On/Off | Off | Prompt for the distance in 5 ft steps up to the maximum. When off, the target moves the full distance. |
| **Stop Adjacent**<br>`stopAdjacent` | On/Off | Off | A pull never moves the target closer than adjacent to the user. |
| **Max Size**<br>`maxSize` | Choice |  | Targets larger than this size are not moved. Choices: None. |

### Animations

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Animation**<br>`animation` | Animation | Cast Beam | Animation played from the user to each target. The movement runs inside it. |

## Used by

<details><summary>34 CPR items</summary>

["Cantrips" (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/_Cantrips__XgAKqonHkBya8otv.json), [Armor Model (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Armor_Model_MndNHs8vGduZUuTb.json), [Blade Flourish (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Blade_Flourish_Do1vCOsepfgsIk3I.json), [Charge (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Charge_xgrQq8sjZCS1lkj7.json), [Charged Tendril (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Charged_Tendril_iOF0ocUKRp0dJgUH.json), [Dispater's Interdiction: Telekinetic Seal (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Dispater_s_Interdiction__Telekinetic_Seal_r3FOmgo06UG2VXqn.json), [Dust Devil: Contact (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Dust_Devil__Contact_NPQhDsZDQSHEMPxP.json), [Elemental Attunement (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Attunement_3BxSyCx1brcNlMGs.json), [Elemental Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Strike_elementalStrike1.json), [Fist of Unbroken Air (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Fist_of_Unbroken_Air_xvF7T7xfcQsKNPnt.json), [Force Ballista (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Force_Ballista_zMkXXJdTXpsiTjXK.json), [Forceful Shot (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Forceful_Shot_l4oQZ8KrSmAmJz7i.json), [Gore (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Gore_jU2kqlpXSnro0WiF.json), [Hammer Throw (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Hammer_Throw_8Tpb8U6m0ex58ohw.json), [Hammering Horns (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Hammering_Horns_5ePggAPq1OGIhQSZ.json), [Maneuvers: Pushing Attack (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Pushing_Attack_tZ0E6XYmPNimmVLk.json), [Metallic Breath Weapon (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Metallic_Breath_Weapon_0yQ97mPxWI6d6hGg.json), [Open Hand Technique (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Open_Hand_Technique_HhgCRP22vj72RonG.json), [Perfected Armor (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Perfected_Armor_OL865qLyHMRVOVYH.json), [Repulsion Breath (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Repulsion_Breath_R4aOk7Dbqx2Iib4V.json), [Repulsion Shield (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Repulsion_Shield_682OLPomaSJHkGcL.json), [Shield Charge (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Shield_Charge_P2DGznWIONi3ve9P.json), [Shove (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2014/Shove_ga6foNaesV3UJFKm.json), [Special Moves: Uppercut (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Special_Moves__Uppercut_flqPLLoRm7rDLHvH.json), [Strike of the Giants: Stone Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Stone_Strike_UZOs39Rtmb1csIW8.json), [Tavern Brawler (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Tavern_Brawler_mvOXJSKGqf7vGSwF.json), [Telekinetic: Shove (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Telekinetic__Shove_QkY5tz2NibBrQrt7.json), [Thorn Whip (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Thorn_Whip_HAUzYzrkcbifhM0P.json), [Thunderbolt Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Thunderbolt_Strike_4EPYAl8DmIGYSqST.json), [Thunderous Smite (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Thunderous_Smite_vpUJ0FpXiaJfKzX1.json), [Thunderwave (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Thunderwave_bJAJgXCpLhN3JFER.json), [Unarmed Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2024/Unarmed_Strike_OEaoocaDgDveYENy.json), [Water Whip (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Water_Whip_hWnjxfEO328mzhK7.json), [Wrath of the Sea: Ongoing (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Wrath_of_the_Sea__Ongoing_Hj7ErKG9QgDgP90g.json)

</details>
