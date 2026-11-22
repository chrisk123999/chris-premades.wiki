[Generics](../wiki/Generics) / Restore Uses

# Restore Uses

Controls when this item's restore activity can be used, and offers to run it when another activity needs a use and
none remain. The restore activity is blocked while no uses are spent. After an offered restore, the original
activity is used again.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `restoreUses` | item | `itemPreTargeting` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Restore Activity**<br>`restoreActivity` | Activity |  | Activity that restores this item's uses. Leave blank to use the first activity that restores a use of this item. |
| **Only Restore When Empty**<br>`requireEmpty` | On/Off | On | Block the restore activity while uses remain. |
| **Offer Restore When Empty**<br>`offerRestore` | On/Off | On | When another activity needs a use and none remain, offer to run the restore activity first. |

## Used by

<details><summary>27 CPR items</summary>

[Bad News (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Bad_News__Exandria__6Lm04WMHVTQIN50N.json), [Baleful Interdict (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Baleful_Interdict_yXibBgsXV2veypTv.json), [Barron's Blunderbuss (Legendary Hunting Rifle) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Barron_s_Blunderbuss__Legendary_Hunting_Rifle__6Evn1tomsuwMf4vZ.json), [Barron's Blunderbuss (Rare Hunting Rifle) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Barron_s_Blunderbuss__Rare_Hunting_Rifle__YnoI1ItI6GXB7cF4.json), [Barron's Blunderbuss (Uncommon Hunting Rifle) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Barron_s_Blunderbuss__Uncommon_Hunting_Rifle__Q7l3xqGuBxuS9Xl7.json), [Barron's Blunderbuss (Very Rare Hunting Rifle) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Barron_s_Blunderbuss__Very_Rare_Hunting_Rifle__s2v70k1fb6AP1CrG.json), [Beguiling Magic (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Beguiling_Magic_YWXOgCzGprmZPZjU.json), [Blunderbuss (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Blunderbuss__Exandria__gz6fDX6AuHwDxxfv.json), [Blunderbuss (Steinhardt's) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Blunderbuss__Steinhardt_s__6E7HX15SzQib5Egh.json), [Dispelling Recovery (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Dispelling_Recovery_KpktfqYL8Cevcu6W.json), [Divine Reaper (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Divine_Reaper_aX9ZKhXCwo4zA5eO.json), [Double-Barrel Shotgun (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Double_Barrel_Shotgun_TWKFAYmarI1KzNUK.json), [Firearm (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Firearm_S6EfIHKwg8Kr3RlR.json), [Firearm (CR) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Firearm__CR__Ii3iBngrC86nYV9a.json), [Flame Bellows (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Flame_Bellows_GHckXApVRl89MF8E.json), [Ghost Walk (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Ghost_Walk_sh9FM8X43RsJIj3B.json), [Hand Mortar (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Hand_Mortar__Exandria__KpL1leRKu6jzGerx.json), [K.O. (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/K_O__CuAFEzU6S578VcB5.json), [Meat Hookshot (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Meat_Hookshot_WAJFRCEHGpX4Whj6.json), [Musket (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Musket__Exandria__sJG9JDQhAc2VfyOQ.json), [Noble Scion (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Noble_Scion_nobleScionFeat01.json), [Palm Pistol (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Palm_Pistol__Exandria__UbDuVXbYibJ44oRx.json), [Pepperbox (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Pepperbox__Exandria__GJj7uoYSgmlUhLeN.json), [Pistol (Exandria) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Pistol__Exandria__pLDHC6XfYnxNMqPv.json), [Psychic Veil (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Psychic_Veil_a6Ccamzi71mek9Un.json), [Rend Mind (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Rend_Mind_jRJXXHJkULfwSz8x.json), [Rifle, Automatic (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Rifle__Automatic_wZSoPUAn0IoSPkRu.json)

</details>
