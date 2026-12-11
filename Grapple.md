[Generics](../wiki/Generics) / Grapple

# Grapple

Attempts to grapple each target before the activity rolls. Replace Activity cancels the activity's own roll.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| **Grapple**<br>`grapple` | activity | `activityPreItemRoll` |
| **Grapple on Hit**<br>`grappleOnHit` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Auto Apply**<br>`auto` | On/Off | Off | Apply the grapple without a save or check from the target. *`grapple` only.* |
| **Check Target Size**<br>`checkSize` | On/Off | On | The grapple fails against a target more than one size larger than the grappler. |
| **Flat DC**<br>`dc` | Formula |  | Escape DC for the grapple. Overrides the activity's save DC. |
| **Bonus**<br>`bonus` | Formula |  | Rolled and added to the grappler's Athletics check when that check sets the escape DC. *`grapple` only.* |
| **Conditions**<br>`conditions` | Choices |  | Extra conditions applied to the target with the grapple. |
| **Use Activity Info**<br>`useActivityInfo` | On/Off | On | The grapple effects take their icon, rules and reach from this activity. Its save DC sets the escape DC. |
| **Replace Activity**<br>`replaceActivity` | On/Off | On | The activity's own roll is canceled and replaced by the grapple. Its consumption still applies. *`grapple` only.* |
| **Max Size**<br>`maxSize` | Choice |  | Targets larger than this size are not grappled. Choices: None. |
| **Escape Disadvantage**<br>`escapeDisadvantage` | On/Off | Off | Checks to escape this grapple have disadvantage. |

## Used by

<details><summary>23 CPR items</summary>

[Adhesive (Object Form Only) (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Adhesive__Object_Form_Only__000033W94MTUOlfA.json), [Adhesive (Object or Terrain Form Only) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Adhesive__Object_or_Terrain_Form_Only__q33Rcpi6B9zaJkt5.json), [Beast's Strike (Sea) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Beast_s_Strike__Sea__Koxe7eHC6aSh0ijc.json), [Claw (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Claw_flAxCxY4w4gWI0x8.json), [Constrict (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Constrict_bWR4onBJjyCm2G8A.json), [Electrified Bite (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Electrified_Bite_tnupAC7aWQjOtHJR.json), [Elemental Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Strike_elementalStrike1.json), [Grab (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Grab_fAYLRN5HKXjFyIHn.json), [Grapple (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2014/Grapple_9wbU6kYxfAaRFrbI.json), [Grappler (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Grappler_RHBkxmZdGXlGkxSk.json), [Grave Strike (Vampire Form Only) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Grave_Strike__Vampire_Form_Only__KiFk4w6QLhqB2OCl.json), [Maneuvers: Grappling Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Maneuvers__Grappling_Strike_ZbkieVs1IvN751kl.json), [Paralyzing Tentacles (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Paralyzing_Tentacles_XePTLY5QKyuT72f2.json), [Pseudopod (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Pseudopod_Hu9aT7vGvpBrFcKL.json), [Pseudopods (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Pseudopods_UPrEVg1trn0GC3tn.json), [Quick Grapple (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Quick_Grapple_ixJZhQGP6diQOxEW.json), [Smother (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Smother_tROeGirB5ceQ3pDx.json), [Tail (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Tail_iC1y4ZSdg6E2pEjb.json), [Tavern Brawler (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Tavern_Brawler_dHV4W7apvzj1yTtS.json), [Tentacle (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Tentacle_qpyR0W6XoYcRyF5v.json), [Tentacles (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Tentacles_n7nl28CLzMiLgLNC.json), [Trunk (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Trunk_d4MlCLjAlyggnxZw.json), [Unarmed Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-misc-2024/Unarmed_Strike_OEaoocaDgDveYENy.json)

</details>
