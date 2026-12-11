[Generics](../wiki/Generics) / Gaze

# Gaze

Rolls the item's save activity against an enemy that starts its turn within range while it and the owner can see each
other. With Allow Avert on, the creature can avert its eyes to skip the save until its next turn, taking disadvantage
on attacks against the owner.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `gaze` | item | `nearbyTurnStart` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Distance**<br>`distance` | Number | `30` | An enemy that starts its turn within this many feet is affected. |
| **Allow Averting**<br>`allowAvert` | On/Off | On | Ask a creature that isn't surprised whether it averts its eyes instead of making the save. |
| **Averting Grants Advantage**<br>`avertGrantsAdvantage` | On/Off | Off | The owner has advantage on attacks against a creature averting its eyes. |

## Used by

<details><summary>3 CPR items</summary>

[Death Gaze (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Death_Gaze_X04Cyao3WfXvvkjd.json), [Petrifying Gaze (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Petrifying_Gaze_3NiGK3eOkIIsJ2jy.json), [Petrifying Gaze (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Petrifying_Gaze_AHPDsU3fVV4BnJKZ.json)

</details>
