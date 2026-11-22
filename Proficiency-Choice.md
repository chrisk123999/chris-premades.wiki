[Generics](../wiki/Generics) / Proficiency Choice

# Proficiency Choice

Prompts for a skill or tool for each target once the roll finishes, then applies an effect built around the choice.
With no targets, the user makes the choice for themselves. A chosen tool the target does not have yet is added with
its default ability. The effect ends with the item's concentration when it has one.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `proficiencyChoice` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Effect**<br>`effect` | Select Effect |  | Effect applied to each target. The {key} placeholder in its change keys becomes the chosen skill or tool path. |
| **Choices**<br>`traits` | Choices | `skills` | Offer skills, tools, or both. |
| **Proficiency**<br>`proficiency` | Choice |  | Limit the choices by the target's current proficiency. Proficient offers only choices with plain proficiency, not expertise. |

## Used by

<details><summary>4 CPR items</summary>

[Borrowed Knowledge (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Borrowed_Knowledge_VNnBNK8PZGKOFOjE.json), [Guidance (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Guidance_mqHe92fMZixoEZJu.json), [Skill Empowerment (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Skill_Empowerment_8v2wUjwtjHglTKda.json), [Whispers of the Dead (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Whispers_of_the_Dead_6bamCENAFkBEMqUs.json)

</details>
