[Generics](../wiki/Generics) / Grapple

# Grapple

Attempts to grapple each target before the activity rolls. The escape DC comes from Flat DC, then the activity's
save DC, then the grappler's Athletics check. With Replace Activity on, the activity's own roll is canceled and its
consumption is kept.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `grapple` | activity | `activityPreItemRoll` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Auto Apply**<br>`auto` | On/Off | Off | Apply the grapple without a save or check from the target. |
| **Check Target Size**<br>`checkSize` | On/Off | On | The grapple fails against a target more than one size larger than the grappler. |
| **Flat DC**<br>`dc` | Formula |  | Escape DC for the grapple. Overrides the activity's save DC. |
| **Bonus**<br>`bonus` | Formula |  | Rolled and added to the grappler's Athletics check when that check sets the escape DC. |
| **Conditions**<br>`conditions` | Choices |  | Extra conditions applied to the target with the grapple. |
| **Use Activity Info**<br>`useActivityInfo` | On/Off | On | The grapple effects take their icon, rules and reach from this activity. Its save DC sets the escape DC. |
| **Replace Activity**<br>`replaceActivity` | On/Off | On | The activity's own roll is canceled and replaced by the grapple. Its consumption still applies. |

## Used by

<details><summary>6 CPR items</summary>

[Elemental Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Strike_elementalStrike1.json), [Grapple (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2014/Grapple_9wbU6kYxfAaRFrbI.json), [Grappler (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Grappler_RHBkxmZdGXlGkxSk.json), [Maneuvers: Grappling Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Maneuvers__Grappling_Strike_ZbkieVs1IvN751kl.json), [Tavern Brawler (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Tavern_Brawler_dHV4W7apvzj1yTtS.json), [Unarmed Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2024/Unarmed_Strike_OEaoocaDgDveYENy.json)

</details>
