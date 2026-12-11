[Generics](../wiki/Generics) / Choose Automation Variant

# Choose Automation Variant

Some features offer a one-time choice of several different abilities, but content modules provide the item
under one identifier. This generic fetches automations for those variants and offers them in a dialog prompt
when the item with this macro is added to a character, munched or catkitted.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `chooseAutomationVariant` | item | `created`, `medkit`, `munched` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **DDBI Only**<br>`ddbiOnly` | On/Off | On | Ignore this macro if the attached item was not provided by DDBI. |
| **Identifiers**<br>`identifiers` | Select Identifiers |  | Identifiers for each item variant. |

## Used by

<details><summary>9 CPR items</summary>

[Breath Weapon Chooser (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Breath_Weapon_Chooser_0Ii7zum65elWbQkP.json), [Celestial Revelation Chooser (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Celestial_Revelation_Chooser_MBxMROsXJT3QFKsB.json), [Chromatic Breath Weapon Chooser (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Chromatic_Breath_Weapon_Chooser_uwvVpfEHrXRBDgft.json), [Chromatic Warding Chooser (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Chromatic_Warding_Chooser_AFCvXxSXuYhKV1bb.json), [Draconblood Breath Weapon Chooser (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Draconblood_Breath_Weapon_Chooser_JHYS5DiZJCbpQtfx.json), [Gem Breath Weapon Chooser (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Gem_Breath_Weapon_Chooser_19azpA1N3mb51odH.json), [Giant Ancestry Chooser (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Giant_Ancestry_Chooser_Os6rKHP1J8nzp9Kq.json), [Metallic Breath Weapon Chooser (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Metallic_Breath_Weapon_Chooser_PUceLVpwORxs2y3h.json), [Shifting Chooser (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Shifting_Chooser_U62U2w8kgQaBNiCQ.json)

</details>
