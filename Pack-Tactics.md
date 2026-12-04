[Generics](../wiki/Generics) / Pack Tactics

# Pack Tactics

Grants advantage on attack rolls against a target that is near one of the attacker's allies. The owner gains it when
another creature hostile to the target is near the target and not incapacitated. Other attackers gain it when the
owner is hostile to their target and near it.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `packTactics` | effect, activity, item | `sceneAttackRollConfig` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Attack Type**<br>`attackType` | Choice | `attack` | Only attacks of this type are affected. |
| **Nearby Range**<br>`range` | Number | `5` | Distance in feet from the target that the creature granting advantage must be within. |
| **Grant Advantage**<br>`benefit` | Choice | `self` | Self grants advantage on the owner's attacks. Allies grants it on other creatures' attacks against targets near the owner. Self and Allies grants both. Choices: Self, Allies, Self and Allies. |

## Used by

<details><summary>4 CPR items</summary>

[Improved Duplicity (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Improved_Duplicity_jKeJlYTisiVTPbht.json), [Pack Tactics (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Pack_Tactics_c0qafyisW1ykLH24.json), [Rage of the Wilds (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Rage_of_the_Wilds_rrjtflJ5htu1U8ai.json), [Totem Spirit: Wolf (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Totem_Spirit__Wolf_jboVXm6wErVrWeNB.json)

</details>
