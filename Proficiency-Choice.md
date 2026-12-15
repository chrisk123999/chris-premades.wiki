[Generics](../wiki/Generics) / Proficiency Choice

# Proficiency Choice

Prompts for a skill, tool, weapon or saving throw for each target once the roll finishes, then applies an effect built around the choice.
With no targets, the user makes the choice for themselves. A chosen tool the target does not have yet is added with
its default ability. The effect ends with the item's concentration when it has one.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `proficiencyChoice` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Effect**<br>`effect` | Select Effect |  | Effect applied to each target. The {key} placeholder in its change keys becomes the chosen skill, tool or ability path. |
| **Choices**<br>`count` | Number | `1` | The number of proficiencies that may be chosen, minimum 1. |
| **Choices**<br>`traits` | Choices | `skills` | Offer skills, tools, saving throws, weapons, or any mix. |
| **Limit Choices**<br>`limit` | Choices |  | Only offer these saving throws, skills, weapons or tools. Empty offers every choice of the selected kinds. |
| **Proficiency**<br>`proficiency` | Choice |  | Limit the choices by the target's current proficiency. Proficient offers only choices with plain proficiency, not expertise. |

## Used by

<details><summary>13 CPR items</summary>

[Aspect of the Beast: Tiger (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Aspect_of_the_Beast__Tiger_WEEFcjvS2D6zwwHQ.json), [Astral Knowledge (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Astral_Knowledge_ejIT61CYiprFibsv.json), [Astral Trance (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Astral_Trance_i5JFzM7Bd2naA5yy.json), [Borrowed Knowledge (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Borrowed_Knowledge_VNnBNK8PZGKOFOjE.json), [Channel Divinity: Knowledge of the Ages (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Channel_Divinity__Knowledge_of_the_Ages_mXqmFebbyb50ZRXt.json), [Elegant Courtier (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Elegant_Courtier_GI0VVUAPDIYqDdEj.json), [Guidance (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Guidance_mqHe92fMZixoEZJu.json), [Muscle Mass (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Muscle_Mass_XE2lCqEnx5zF4THW.json), [Mystical Erudition (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Mystical_Erudition_IxlpyaPe4A3sGxJX.json), [Severed from Dreams (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Severed_from_Dreams_dqQm5r7np2rQUssh.json), [Skill Empowerment (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Skill_Empowerment_8v2wUjwtjHglTKda.json), [Trance (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Trance_EUFWvMuToqHuU7cJ.json), [Whispers of the Dead (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Whispers_of_the_Dead_6bamCENAFkBEMqUs.json)

</details>
