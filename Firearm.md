[Generics](../wiki/Generics) / Firearm

# Firearm

Applies firearm rules and the explosive, recoil and blaring weapon properties to the weapon. A natural attack roll at
or below the misfire score misses and damages the firearm, and a damaged or broken firearm can't attack. The item's
`repair` activity rolls a tinker's tools check against 8 + the misfire score, and a failure breaks the firearm. The
workflow property `firearmMisfireBonus` raises the misfire score for one attack, and `firearmNoMisfire` stops that
attack from misfiring.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `firearm` | item | `itemPreTargeting`, `itemPreambleComplete`, `itemAttackRollComplete`, `itemRollFinished` |

## Options

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Misfire Score**<br>`misfire` | Number | `0` | A natural attack roll at or below this score misfires. Set to 0 to turn misfires off. |

### Homebrew

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Misfire Increase Without Proficiency**<br>`unproficientPenalty` | Number | `1` | Added to the misfire score when the wielder isn't proficient with the firearm. |

## Used by

<details><summary>13 CPR items</summary>

[Bad News (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Bad_News__Exandria__6Lm04WMHVTQIN50N.json), [Blunderbuss (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Blunderbuss__Exandria__gz6fDX6AuHwDxxfv.json), [Blunderbuss (Steinhardt's) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Blunderbuss__Steinhardt_s__6E7HX15SzQib5Egh.json), [Double-Barrel Shotgun (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Double_Barrel_Shotgun_TWKFAYmarI1KzNUK.json), [Firearm (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Firearm_S6EfIHKwg8Kr3RlR.json), [Firearm (CR) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Firearm__CR__Ii3iBngrC86nYV9a.json), [Flame Bellows (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Flame_Bellows_GHckXApVRl89MF8E.json), [Hand Mortar (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Hand_Mortar__Exandria__KpL1leRKu6jzGerx.json), [Meat Hookshot (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Meat_Hookshot_WAJFRCEHGpX4Whj6.json), [Musket (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Musket__Exandria__sJG9JDQhAc2VfyOQ.json), [Palm Pistol (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Palm_Pistol__Exandria__UbDuVXbYibJ44oRx.json), [Pepperbox (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Pepperbox__Exandria__GJj7uoYSgmlUhLeN.json), [Pistol (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Pistol__Exandria__pLDHC6XfYnxNMqPv.json)

</details>
