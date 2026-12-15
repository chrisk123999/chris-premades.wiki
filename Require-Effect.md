[Generics](../wiki/Generics) / Require Effect

# Require Effect

Cancels the activity unless its user has an effect with one of the listed identifiers or is concentrating on one of
the listed spells. With Invert on, the activity is canceled while such an effect is active instead.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `requireEffect` | activity | `activityPreItemRoll` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Effects**<br>`effects` | Select Identifiers |  | Identifiers of the effects the user must have. Any one of them is enough. |
| **Concentration Spells**<br>`concentrationSpells` | Select Identifiers |  | Spell identifiers that also count as the required effect while the user is concentrating on one of them. |
| **Invert**<br>`invert` | On/Off | Off | The activity is blocked while one of the effects is active instead. |

## Used by

<details><summary>9 CPR items</summary>

[Cloak of Shadows (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Cloak_of_Shadows_h0Gheeq8bA6Lt5pH.json), [Divine Intervention (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Divine_Intervention_qPrVelysK7cztiQK.json), [Electrified Bite (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Electrified_Bite_tnupAC7aWQjOtHJR.json), [Javelin (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Javelin_j0RGrSQvRVNzxYwB.json), [Mind-Poison Dagger (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Mind_Poison_Dagger_wnbmzN8bUqrI6zIU.json), [Slam (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Slam_jBVoeSezxI2PIyYB.json), [Smother (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Smother_tROeGirB5ceQ3pDx.json), [Telekinetic Master (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Telekinetic_Master_NUwy2mFnHDYdZrwY.json), [War Pick (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/War_Pick_iUgoqUzL55F1Ol9g.json)

</details>
