[Generics](../wiki/Generics) / Blade Spell

# Blade Spell

Makes an attack with one of the caster's equipped weapons against a single target, then applies effects and activities
to the hit target and to chosen creatures near it. The weapon attack can use a different ability and damage type and
gain extra damage dice. A weapon with `weaponAnimation` plays its own animation in step with this item's animation.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `bladeSpell` | item | `itemRollFinished` |

## Options

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Activity**<br>`activityId` | Activity |  | Only run when this activity is used. Leave blank to run on any activity. |
| **Melee Weapons Only**<br>`meleeOnly` | On/Off | On | Only offer equipped melee weapons. |
| **Proficient Weapons Only**<br>`proficientOnly` | On/Off | Off | Only offer weapons the caster is proficient with. |
| **Ability**<br>`ability` | Choice | `default` | Ability used for the weapon's attack and damage rolls. Spellcasting uses this spell's spellcasting ability. Choices: DND5E.Default, DND5E.SpellAbility. |
| **Damage Types**<br>`damageTypes` | Choices |  | Damage types that can replace the weapon's damage type. |
| **Optional Damage Replacement**<br>`optionalDamageReplacement` | On/Off | Off | Let the caster keep the weapon's normal damage type. |
| **Extra Dice Formula**<br>`bonusDamageDieFormula` | Formula |  | Formula for the number of extra damage dice. Leave blank to use cantrip scaling. |
| **Die Size**<br>`bonusDamageDieDenomination` | Number | `0` | Die size of the extra damage dice added to the weapon attack. 0 adds none. |
| **Extra Damage Types**<br>`bonusDamageTypes` | Choices |  | Damage types of the extra damage dice. |
| **On-Hit Effect**<br>`onHitEffect` | Select Effect |  | Effect applied to the target when the weapon attack hits. |
| **On-Hit Activity**<br>`activityOnHit` | Activity |  | Activity used against the target when the weapon attack hits. |
| **Nearby Effect**<br>`effectNearby` | Select Effect |  | Effect applied to chosen creatures near the hit target. |
| **Nearby Effect Range**<br>`effectNearbyRange` | Number | `5` | Distance from the hit target in which creatures can receive the nearby effect. |
| **Nearby Effect Targets**<br>`effectNearbyTargets` | Number | `1` | Maximum number of creatures that receive the nearby effect. |
| **Nearby Activity**<br>`activityNearby` | Activity |  | Activity used against creatures near the hit target. The activity's target count limits how many can be chosen. |
| **Nearby Activity Range**<br>`activityNearbyRange` | Number | `5` | Distance from the hit target in which creatures can be chosen for the nearby activity. |

### Animations

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Animation**<br>`animation` | Animation | None | Played from the caster to the target. It can play the weapon's own animation at the moment of the hit, and a leap from the hit target to each nearby target of the nearby activity. |

## Used by

<details><summary>3 CPR items</summary>

[Booming Blade (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Booming_Blade_GFKKf63d2F5OBjCX.json), [Green-Flame Blade (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Green_Flame_Blade_thOwK2n5EXjV4iJr.json), [True Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/True_Strike_qRXJYyQXej8O6EJ9.json)

</details>
