[Generics](../wiki/Generics) / Context Advantage

# Context Advantage

Offers advantage as a roll option on the chosen ability checks, saving throws, skill checks and tool checks. An item
must be equipped, and attuned if it needs attunement. The option is not offered when the roll already has advantage.
With a roll activity set, the owner is asked before the roll instead and pays that activity's costs for advantage.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `contextAdvantage` | effect, item | `actorContext`, `actorSituational`, `actorContext`, `actorSituational`, `actorContext`, `actorSituational`, `actorContext`, `actorSituational` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Check Abilities**<br>`check` | Choices |  | Abilities whose checks get the option. Skill and tool checks that use these abilities also get it. |
| **Save Abilities**<br>`save` | Choices |  | Saving throws that get the option. |
| **Skills**<br>`skill` | Choices |  | Skills whose checks get the option. |
| **Tools**<br>`tool` | Choices |  | Tools whose checks get the option. |
| **Blocking Conditions**<br>`statuses` | Choices |  | The option is not offered while the creature has one of these conditions. |
| **Label**<br>`label` | Text |  | Name shown on the roll option. {name} is replaced with the document name. Leave blank to use the document name. |
| **Roll Activity**<br>`rollActivity` | Activity |  | Items only. Ask before the roll and use this activity, paying its costs, for advantage. |

## Used by

<details><summary>25 CPR items</summary>

[Amulet of the Lycanthrope (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Amulet_of_the_Lycanthrope_PUQzTi8O2WB73ufp.json), [Aspect of the Beast: Bear (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Aspect_of_the_Beast__Bear_dHSVWzYraQ3stVs1.json), [Boots of Elvenkind (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Boots_of_Elvenkind_RdgN9HFuIixDtgae.json), [Bullying Shot (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Bullying_Shot_HUdn0HHwWsbvWPhx.json), [Danger Sense (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Danger_Sense_ZV5IgMmblBhv5XgA.json), [Danoth's Visor (Awakened) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Danoth_s_Visor__Awakened__tiblXBHFXlvTQ84f.json), [Danoth's Visor (Dormant) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Danoth_s_Visor__Dormant__tTYMWBYNAK2T979x.json), [Danoth's Visor (Exalted) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Danoth_s_Visor__Exalted__LvrPPhOJGyy01zGf.json), [Duergar Resilience (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Duergar_Resilience_Tu4E0521VwGYuTAY.json), [Eyes of Minute Seeing (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Eyes_of_Minute_Seeing_fEBzr2v2anqJGuux.json), [Eyes of the Eagle (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Eyes_of_the_Eagle_Gyj8GYoi3TSso0V4.json), [Forceful Presence (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Forceful_Presence_5uG20uh4a0fUlKcE.json), [Form of the Beast (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Form_of_the_Beast_OsudEPOdw5VMIbjR.json), [Grim Psychometry (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Grim_Psychometry_wcIJAnvVhPGUH36o.json), [Harkon's Bite (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Harkon_s_Bite_MsolzJYEZJ3DeTVd.json), [Heightened Senses (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Heightened_Senses_LtxRopNm8Ee7J6E9.json), [Hunter's Bane (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Hunter_s_Bane_tPx1SXW77eDo9wMo.json), [I Pierced the Illusion (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/I_Pierced_the_Illusion_R1OMU6LKKm1LiOw4.json), [Keen Hearing and Smell (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Keen_Hearing_and_Smell_Kl6TSUGS9UH52fMH.json), [Keen Sight (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Keen_Sight_b5C0HHt6JdU527tu.json), [Keen Smell (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Keen_Smell_k9pvTwMxFrgNuPYa.json), [Keen Smell (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Keen_Smell_soODE0UfSSoeiS2h.json), [Labyrinthine Recall (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Labyrinthine_Recall_pZDBDH6Qp3oGOFbb.json), [Unarguable Wizardry (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Unarguable_Wizardry_1akBok1dpVtoV8XV.json), [Unicorn Spirit (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Unicorn_Spirit_spiritTotemUnic1.json)

</details>
