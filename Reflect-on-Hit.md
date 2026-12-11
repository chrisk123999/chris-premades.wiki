[Generics](../wiki/Generics) / Reflect on Hit

# Reflect on Hit

Rolls an activity against each creature that hits the effect's bearer with an attack, before the attack's damage is
applied. The activity comes from the effect's source item, or from the item a transferred effect sits on. A bearer
with several same-named effects reflects once, from the one with the highest cast level.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `reflectOnHit` | effect | `targetAttackRollComplete` |

## Options

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Roll Activity**<br>`rollActivity` | Activity |  | Activity on the effect's source item rolled against the attacker, at the level the effect was cast. |
| **Attack Type**<br>`attackType` | Choice |  | Only attacks of this type are affected. |
| **Range**<br>`range` | Number | `0` | Only trigger when the attacker is within this distance. 0 ignores distance. |
| **Require Temporary Hit Points**<br>`requireTempHP` | On/Off | Off | Only trigger while the effect's bearer has temporary hit points. |
| **Once Per Turn**<br>`oncePerTurn` | On/Off | Off | Only trigger once per turn for each bearer. Outside combat it always triggers. |

### Animations

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Animation**<br>`animation` | Animation | Cast Beam | Played from the bearer to the attacker. |

## Used by

<details><summary>11 CPR items</summary>

[Armor of Agathys (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Armor_of_Agathys_PjuAKxlpM4l9zrbi.json), [Death Armor (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Death_Armor_rJ5azVRGXqJwi1Xx.json), [Fire Aura (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Fire_Aura_VfeRRTWv9GlhfV7U.json), [Fire Form (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Fire_Form_Tk805QMzJVc9RUWr.json), [Fire Shield (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Fire_Shield_WiFTWBHC4xTzkJ2i.json), [Heated Body (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Heated_Body_RUJMg5PXAEJOFrVi.json), [Heated Body (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Heated_Body_lPfsWlFB95E19IOq.json), [Heated Body (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Heated_Body_liIt2FXzwe4FN1AN.json), [Heated Body (Metal Only) (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Heated_Body__Metal_Only__TCt88RQ6nmDa7iVv.json), [Shadow of Moil (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Shadow_of_Moil_6KMnRNiTHBW0fSDJ.json), [Spirits from Beyond (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Spirits_from_Beyond_hpxUqFXkl1SmuzCc.json)

</details>
