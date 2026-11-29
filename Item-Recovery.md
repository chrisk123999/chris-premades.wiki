[Generics](../wiki/Generics) / Item Recovery

# Item Recovery

Gives another item on the actor an extra uses recovery entry through an enchantment. The enchantment is replaced when
the recovery changes.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `itemRecovery` | item | `created`, `medkit`, `munched` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Identifier**<br>`identifier` | Text |  | Identifier of the item on the actor that gains the recovery. |
| **Recovery Period**<br>`period` | Choice | `initiative` | When the extra recovery happens. |
| **Formula**<br>`formula` | Formula |  | Formula for the uses recovered. Leave empty to recover all uses. |

## Used by

<details><summary>8 CPR items</summary>

[Advanced Artifice (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Advanced_Artifice_XLZIXRiSFXbR4on6.json), [Improved Warding Flare (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Improved_Warding_Flare_Mzs3ndaPinFZnVsP.json), [Legion of One (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Legion_of_One_6pJs1Jds94oZmZF8.json), [Perfect Focus (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Perfect_Focus_b5YXQHORw9vIKmaF.json), [Perfect Self (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Perfect_Self_66vHW915TsHxyUoN.json), [Relentless (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Relentless_yoAEzVMcR1nmQ48j.json), [Superior Inspiration (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Superior_Inspiration_S4YTwKY5KbO6GY94.json), [Tireless Spirit (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Tireless_Spirit_1CUhN7ijktSxRwa4.json)

</details>
