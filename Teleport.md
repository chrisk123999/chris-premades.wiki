[Generics](../wiki/Generics) / Teleport

# Teleport

Teleports the user, every target or the targets that failed their save once the activity's roll finishes, or swaps the user with
a target. The user picks every destination. Set the workflow property `chris-premades.teleportCompanions` to an
array of token ids to preselect companions.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `teleport` | activity | `activityPreambleComplete`, `activityRollFinished` |

## Options

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Teleported Creatures**<br>`targets` | Choice | `self` | Teleport the user, each target, each target that failed its save, or the user to a space near one of the targets. Swap With a Target trades places with the first target that failed its save. Choices: Self, Failed Saves, Each Target, Near a Target, Swap With a Target. |
| **Range**<br>`range` | Formula |  | Maximum teleport distance. @item.level uses the cast level and @scaling uses the spell's scaling value. Leave blank to use the activity's own range. |
| **Range From Utility Roll**<br>`rangeFromRoll` | On/Off | Off | Use the activity's utility roll total as the maximum teleport distance. Falls back to Range, then the activity's own range, when nothing was rolled. |
| **Require Sight**<br>`requireSight` | On/Off | On | Only allow spaces the user can see. Turn off for teleports that need no sight. |
| **Companions**<br>`companions` | Number | `0` | How many allies within Companion Range the user may bring along on a self teleport. They keep their position relative to the user and are removed from the activity's targets. |
| **Companion Range**<br>`companionRange` | Number | `5` | Distance from the user within which allies can be chosen as companions. |
| **Companion Placement Range**<br>`companionPlacement` | Number | `0` | Each companion gets its own destination within this distance of the user's new space. 0 keeps their positions relative to the user. |
| **Companions No Larger Than User**<br>`companionMaxSize` | On/Off | Off | Only allies no larger than the user can be chosen as companions. |
| **Only Spaces Visited This Turn**<br>`visitedThisTurn` | On/Off | Off | On a self teleport, only allow spaces the user occupied earlier this turn. |
| **Re-aim Out of Antimagic**<br>`antimagicReaim` | On/Off | Off | When the chosen space is in an area of antimagic, reopen the crosshair instead of failing the teleport. |
| **Exclude the User**<br>`excludeUser` | On/Off | Off | On a self teleport, remove the user from the activity's targets. Use for areas centered on the space the user leaves. |

### Animations

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Animation**<br>`animation` | Animation | Misty Step | Played during the teleport. |

## Used by

<details><summary>32 CPR items</summary>

[Blessing of the Raven Queen (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Blessing_of_the_Raven_Queen_tF47sxxc7ZVnuy28.json), [Blink (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Blink_uk9mCwURvCX5zfQz.json), [Boots of the Winding Path (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2024/Boots_of_the_Winding_Path_7zmYBDc2bGX2dali.json), [Branches of the Tree (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Branches_of_the_Tree_YvRrcC8L2rWXiDLw.json), [Claws (Yugoloth Only) (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Claws__Yugoloth_Only__FZXwJE3sr0883bGp.json), [Cloud's Jaunt (Cloud Giant) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Cloud_s_Jaunt__Cloud_Giant__7tic3y2F2RQVJp6j.json), [Dragon-Touched Focus (Stirring / Gem) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Dragon_Touched_Focus__Stirring___Gem__aYRUhroRzfh5Ysjf.json), [Elemental Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Elemental_Strike_elementalStrike1.json), [Far Step (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Far_Step_8wRrSBq5es2zzgwC.json), [Fiery Teleportation (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Fiery_Teleportation_STxemJdKht3Uta0d.json), [Guile of the Cloud Giant: Cloudy Escape (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Guile_of_the_Cloud_Giant__Cloudy_Escape_vPUGLjZKMq1LxfOr.json), [Hidden Paths (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Hidden_Paths_8wM8Wg9ya7VGP05m.json), [Interdict Boons: Conflagrant Channel (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Interdict_Boons__Conflagrant_Channel_pue00peAelKq5bB8.json), [Interdict Boons: Flash of Brimstone (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Interdict_Boons__Flash_of_Brimstone_sSx6BrzOLKjoYZJ0.json), [Mapping Magic (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Mapping_Magic_CVKuBkv6Gtvz8WpQ.json), [Misty Step (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Misty_Step_wSqfN94GpKMI23FN.json), [Moonlight Step (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Moonlight_Step_CjA4ai4muJJfTgUO.json), [Protective Bond (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Protective_Bond_WWu5OMGQDLASl10N.json), [Shadow Step (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Shadow_Step_KCj5awEfpn9YvTr0.json), [Shadow Walk (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Shadow_Walk_az2u2qc5IVBJPK3i.json), [Soul Blades (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Soul_Blades_cCg70iIpQiE4X7Ut.json), [Spirits from Beyond (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Spirits_from_Beyond_hpxUqFXkl1SmuzCc.json), [Starlight Step (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Starlight_Step_fsUOZqiRWu4IVUlk.json), [Steel Wind Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Steel_Wind_Strike_TCek7fsmIWt7A3mD.json), [Switcheroo (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Switcheroo_swItcheRoo2014aa.json), [Teleport (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Teleport_VQccat2Qmm3NpiyG.json), [Thunder Step (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Thunder_Step_C7MrT1NBhPVDY6Fk.json), [Travel along the Tree (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Travel_along_the_Tree_jPAQ9wxn5izfUpBc.json), [Vortex Warp (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Vortex_Warp_PTrGIyuolcil7nTH.json), [Wild Surge (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Wild_Surge_niiSeHGV0Radp4pF.json), [Wraps of Dyamak (Awakened) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Wraps_of_Dyamak__Awakened__mtb442PIUs1wXe4R.json), [Wraps of Dyamak (Exalted) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-equipment-2014/Wraps_of_Dyamak__Exalted__4jqo7cPqTyh46i3D.json)

</details>
