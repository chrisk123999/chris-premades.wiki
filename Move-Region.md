[Generics](../wiki/Generics) / Move Region

# Move Region

Moves the region an earlier activity placed to the area this activity places, then deletes the new area. A cast
activity as the source moves the region its spell placed. Lights made dependent on the region follow it to its new
center, and a region spread around corners spreads again from there. When no placed region is found or the move is
out of range, the new area is deleted and nothing moves.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `moveRegion` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Source Activity**<br>`sourceActivityId` | Activity |  | Activity that placed the region this activity moves. |
| **Maximum Range**<br>`maxRange` | Number | `0` | Furthest the region's center can move from its old center. 0 ignores distance. |

## Used by

<details><summary>6 CPR items</summary>

[Conjure Celestial (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Conjure_Celestial_AeJR4YgBbZ5b9joY.json), [Dawn (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Dawn_mX1tjq19mW3QC4Vc.json), [Gust of Wind (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Gust_of_Wind_jDhXYksO5uBtWSWw.json), [Moonbeam (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Moonbeam_z92oDaB1tWGoASy3.json), [Nature's Sanctuary (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Nature_s_Sanctuary_NMGdAD3AKIrpVIEK.json), [Shadow Arts (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Shadow_Arts_khdTriwtlWKMw8FW.json)

</details>
