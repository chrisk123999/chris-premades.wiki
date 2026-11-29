[Generics](../wiki/Generics) / Proficiency Choice

# Proficiency Choice

Prompts for a skill, tool or saving throw for each target once the roll finishes, then applies an effect built around the choice.
With no targets, the user makes the choice for themselves. A chosen tool the target does not have yet is added with
its default ability. The effect ends with the item's concentration when it has one.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `proficiencyChoice` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Effect**<br>`effect` | Select Effect |  | Effect applied to each target. The {key} placeholder in its change keys becomes the chosen skill, tool or ability path. |
| **Choices**<br>`traits` | Choices | `skills` | Offer skills, tools, saving throws, or any mix. |
| **Limit Choices**<br>`limit` | Choices |  | Only offer these saving throws, skills or tools. Empty offers every choice of the selected kinds. |
| **Proficiency**<br>`proficiency` | Choice |  | Limit the choices by the target's current proficiency. Proficient offers only choices with plain proficiency, not expertise. |

## Used by

<details><summary>7 CPR items</summary>

[Borrowed Knowledge (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Borrowed_Knowledge_VNnBNK8PZGKOFOjE.json), [Elegant Courtier (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Elegant_Courtier_GI0VVUAPDIYqDdEj.json), [Guidance (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Guidance_mqHe92fMZixoEZJu.json), [Muscle Mass (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Muscle_Mass_XE2lCqEnx5zF4THW.json), [Mystical Erudition (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Mystical_Erudition_IxlpyaPe4A3sGxJX.json), [Skill Empowerment (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Skill_Empowerment_8v2wUjwtjHglTKda.json), [Whispers of the Dead (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Whispers_of_the_Dead_6bamCENAFkBEMqUs.json)

</details>
