[Generics](../wiki/Generics) / Next Hit Rider

# Next Hit Rider

Adds bonus damage to the actor's next hit, then rolls a rider activity from the origin spell on the target and removes
the effect. With no bonus, the next hit only triggers the rider. Effects the rider creates on its targets end when the
spell's concentration ends.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `nextHitRider` | effect | `actorOptionalBonusDamage`, `actorRollFinished`, `targetOptionalBonusDamage`, `targetRollFinished` |

## Options

### Animations

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Animation**<br>`animation` | Animation | None | Played on the hit target when the rider is used. |

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Damage Bonus**<br>`bonus` | Formula |  | Extra damage added on the next hit. @scaling is the number of levels the spell was upcast. |
| **Damage Type**<br>`bonusDamageType` | Choice |  | Damage type of the bonus. None uses the attack's damage type. |
| **Attack Type**<br>`attackType` | Choice |  | Only attacks of this type are affected. |
| **Roll Activity**<br>`rollActivity` | Activity |  | Activity rolled on the hit target after the bonus damage. |
| **Nearby Range**<br>`riderNearbyRange` | Number | `0` | The rider activity also targets creatures within this distance of the hit target. 0 targets the hit target only. |
| **End Spell**<br>`endSpell` | Choice | `never` | When the origin spell ends after the rider activity is rolled. With concentration, the concentration effect is removed. Choices: Never, Always, When the Target Saves. |
| **Next Attack Against**<br>`incoming` | On/Off | Off | The bonus applies to the next attack against the creature with this effect, from any attacker. The effect ends after that attack. |

## Used by

<details><summary>10 CPR items</summary>

[Blinding Smite (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Blinding_Smite_W23eL6uYFFKFICRW.json), [Branding Smite (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Branding_Smite_cAhCNQn8DhzRS4o4.json), [Hail of Thorns (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Hail_of_Thorns_rErAGgcnd4kZ0C65.json), [Maneuvers: Battle Shout (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Maneuvers__Battle_Shout_o1TsWeO87lD2uapa.json), [Perfected Armor (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Perfected_Armor_OL865qLyHMRVOVYH.json), [Prepare (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2014/Prepare_zTpPxQCb38XZ595V.json), [Searing Smite (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Searing_Smite_x4lkzaK3aDLLKFVg.json), [Staggering Smite (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Staggering_Smite_G745yc1awAaRUtRd.json), [Thunderous Smite (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Thunderous_Smite_YsMKEjLC1IfgJh5i.json), [Wrathful Smite (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Wrathful_Smite_Ws601XkNBfMKTItW.json)

</details>
