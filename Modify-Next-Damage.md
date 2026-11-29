[Generics](../wiki/Generics) / Modify Next Damage

# Modify Next Damage

Maximizes or doubles the next damage roll made by the actor that has this effect, or the next damage roll that hits
it.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `modifyNextDamage` | effect | `actorDamageRollComplete`, `targetDamageRollComplete`, `actorRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Mode**<br>`mode` | Choice | `maximize` | Maximize every damage die, or count every damage roll twice. Choices: Maximize, Double. |
| **Item Types**<br>`itemTypes` | Choices |  | Only damage from these item types is modified. Leave empty to allow any item. |
| **Max Spell Level**<br>`maxSpellLevel` | Number | `9` | Spells cast above this level are not modified. |
| **Weapon Types**<br>`weaponTypes` | Choices |  | Only modify rolls from weapons of these types. |
| **Attack Type**<br>`attackType` | Choice |  | Only attacks of this type are affected. |
| **Require a Hit**<br>`requireHit` | On/Off | Off | Only modify attacks that hit. |
| **Incoming Damage**<br>`incoming` | On/Off | Off | Modify the next matching damage roll that hits the bearer instead of the bearer's own. |
| **Remove After Use**<br>`consume` | On/Off | On | Delete the effect once it modifies a damage roll. |
| **End After**<br>`consumeOn` | Choice | `roll` | Attack also ends the effect after the bearer's next matching attack, even on a miss. Choices: Damage Roll, Attack. |
| **Roll Activity**<br>`rollActivity` | Text |  | Roll this activity of the effect's origin item when the effect changes a damage roll. |

## Used by

<details><summary>5 CPR items</summary>

[Double Damage (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2024/Double_Damage_ZSixx2Bgh6KOViQV.json), [Haymaker (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Haymaker_woc4IB6S3KuW5rjp.json), [Maximize Damage (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2024/Maximize_Damage_gX6VkczMgaFKcdnR.json), [Potion of Maximum Power (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Potion_of_Maximum_Power_DcNv734CqM6gbVp3.json), [School of Hard Knocks (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/School_of_Hard_Knocks_ELeiCNIBusIF51q8.json)

</details>
