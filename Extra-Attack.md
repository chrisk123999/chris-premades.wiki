[Generics](../wiki/Generics) / Extra Attack

# Extra Attack

After the activity is used, splits a number of attacks with another item on the actor among enemies within that
item's range. Enemies the activity targeted are offered first, and the prompt repeats until every attack is made.
A result of 0 from the `actorExtraAttack` called event cancels all of them.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `extraAttack` | activity | `activityRollFinished` |

## Options

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Attacks**<br>`attacks` | Number | `2` | Number of attacks made. |
| **Prompt for Targets**<br>`prompt` | On/Off | On | Prompt for targets and make the attacks automatically. When off, the attacks are left to be rolled by hand. |
| **Skip Dead And Unconscious**<br>`skip` | On/Off | On | Dead and unconscious creatures cannot be chosen, and remaining attacks move on once a target drops. |
| **Identifier**<br>`identifier` | Text | `unarmed-strike` | Identifier of the item on the actor that makes each attack. |

### Animations

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Animation**<br>`animation` | Animation | Flurry Of Blows | Played from the attacker to the target on each attack. |

## Notes

- Return a number from the "actorExtraAttack" called event (async) to modify the number of attacks.
  - Data available: workflow, baseCount, macroActivity.

## Used by

<details><summary>6 CPR items</summary>

[Cloak of Shadows (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Cloak_of_Shadows_h0Gheeq8bA6Lt5pH.json), [Fisticuffs (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Fisticuffs_5hJ97ihgg68TUVrp.json), [Ki (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Ki_02NOkS9NWeMjIdrz.json), [Monk's Focus (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Monk_s_Focus_dV2JQJKDn469bcF7.json), [Moxie (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Moxie_Wbgm3vM6bhzctehv.json), [Thunderous Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Thunderous_Strike_1dRIxLELDk749ak8.json)

</details>
