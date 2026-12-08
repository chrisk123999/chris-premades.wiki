[Generics](../wiki/Generics) / Breathing

# Breathing

Lets the creature that has this item or active effect breathe water, or not need to breathe at all. Environment areas
skip Holding Breath for that creature. Adding or removing the document resyncs the creature's tokens with their
environment areas.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `breathing` | effect, item | `created`, `deleted`, `updated`, `created`, `deleted` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Breathes**<br>`mode` | Choice | `water` | Environment areas don't make the creature hold its breath where it can breathe. Choices: Water and air, Doesn't need to breathe. |

## Used by

<details><summary>4 CPR items</summary>

[Amphibious (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Amphibious_L7GKYVP68iM1EwOO.json), [Cap of Water Breathing (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Cap_of_Water_Breathing_RmQZMZhzfxPM2csR.json), [Potion of Water Breathing (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Potion_of_Water_Breathing_PXtqrhRYF11AxZNr.json), [Water Breathing (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Water_Breathing_P5J3IkMqthVQbHvP.json)

</details>
