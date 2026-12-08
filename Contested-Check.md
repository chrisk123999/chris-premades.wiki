[Generics](../wiki/Generics) / Contested Check

# Contested Check

Rolls a skill or ability check for the user and sets the activity's check DC to the result, so targets contest it
with the activity's own check. Declining the roll cancels the use.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `contestedCheck` | activity | `activityTargeting`, `activityPreambleComplete` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Skills**<br>`sourceSkills` | Choices |  | Skills the user contests with. The highest total is rolled. The activity's own check is the target's side. |
| **Abilities**<br>`sourceAbilities` | Choices |  | Ability checks the user contests with when no skill is set. The highest modifier is rolled. |
| **Max Size**<br>`advantageMaxSize` | Choice |  | Roll the contest with advantage when every target is this size or smaller. Choices: None. |
| **Size Check**<br>`sizeCheck` | Choice |  | Remove targets that are too large or immune for this grapple or shove. Choices: None, Grapple, Shove (Push), Shove (Prone). |
| **Grappled Targets Only**<br>`grappledOnly` | On/Off | Off | Remove targets the user is not grappling. Cancels the use when no target is left. |

## Used by

<details><summary>5 CPR items</summary>

[Body Thief (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Body_Thief_fea7CEymLqa7teMC.json), [Grappler (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Grappler_Ou3V5p5GOJm1yLvE.json), [Insightful Fighting (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Insightful_Fighting_3aYiYvYtydsPLKSd.json), [Shove (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2014/Shove_ga6foNaesV3UJFKm.json), [Soul of Deceit (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Soul_of_Deceit_TrfZKMPPCVSuGQvu.json)

</details>
