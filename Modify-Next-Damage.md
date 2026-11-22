[Generics](../wiki/Generics) / Modify Next Damage

# Modify Next Damage

Maximizes or doubles the next damage roll made by the actor that has this effect.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `modifyNextDamage` | effect | `actorDamageRollComplete` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Mode**<br>`mode` | Choice | `maximize` | Maximize every damage die, or count every damage roll twice. Choices: Maximize, Double. |
| **Item Types**<br>`itemTypes` | Choices |  | Only damage from these item types is modified. Leave empty to allow any item. |
| **Max Spell Level**<br>`maxSpellLevel` | Number | `9` | Spells cast above this level are not modified. |
| **Remove After Use**<br>`consume` | On/Off | On | Delete the effect once it modifies a damage roll. |

## Used by

<details><summary>3 CPR items</summary>

[Double Damage (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2024/Double_Damage_ZSixx2Bgh6KOViQV.json), [Maximize Damage (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2024/Maximize_Damage_gX6VkczMgaFKcdnR.json), [Potion of Maximum Power (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Potion_of_Maximum_Power_DcNv734CqM6gbVp3.json)

</details>
