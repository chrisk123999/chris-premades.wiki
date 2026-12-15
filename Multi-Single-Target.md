[Generics](../wiki/Generics) / Multi Single Target

# Multi Single Target

Splits a rolled number of single-target attacks among the activity's targets and rolls the attack activity once per
attack. Active effects on the user that add to `flags.chris-premades.multiSingleTarget.<item identifier>` add to the
number of attacks.
Each target can be offered a reaction spell before its attacks. The rolled attacks carry the
`chris-premades.multiSingleTarget` workflow option with the number of attacks remaining.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `multiSingleTarget` | item | `itemRollFinished` |

## Options

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Activity**<br>`activityId` | Activity |  | The attacks are only made when this activity is used. |
| **Formula**<br>`formula` | Formula | `@item.level` | Number of attacks, where @item.level is the cast level, @scaling is the spell's scaling value, and an effect adding to flags.chris-premades.multiSingleTarget.<item identifier> on the caster adds more. |
| **Skip Dead And Unconscious**<br>`skipDeadAndUnconscious` | On/Off | On | Targets at 0 hit points get no further attacks. |
| **Attack Activity**<br>`attackActivityId` | Activity |  | Activity rolled once for each attack. |
| **Reaction Item Identifiers**<br>`reactionItemIdentifiers` | Select Identifiers |  | Spells each target is offered as a reaction before its attacks. |
| **Reaction Effect Identifiers**<br>`reactionEffectIdentifiers` | Select Identifiers |  | Effects that mark a target as having reacted. Attacks against that target play the animation as a miss. |
| **Utility Roll As Damage**<br>`utilityRollAsDamage` | On/Off | Off | The activity's utility roll total replaces the attack activity's damage. |
| **Combine Attacks**<br>`combineAttacks` | On/Off | Off | Roll one attack per target. The attack's first damage part rolls one die per attack allocated to that target. |

### Animations

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Animation**<br>`animation` | Animation | Magic Missile | Played from the user to the target on each attack. |

## Used by

<details><summary>6 CPR items</summary>

[Aegir's Breath (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Aegir_s_Breath_jQn0VRLly1DCp1Ei.json), [Darkbolt (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Darkbolt_QDswIqiFwQPsSO4p.json), [Eldritch Blast (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Eldritch_Blast_GIWWhOqWKRVbotF0.json), [Magic Missile (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Magic_Missile_7ogMag9zkOqfjt2p.json), [Scorching Ray (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Scorching_Ray_b5QjV4tsv31a9vmL.json), [Spellfire Flare (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Spellfire_Flare_nY8v7uVD3GM2qgWG.json)

</details>
