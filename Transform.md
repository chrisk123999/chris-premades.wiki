[Generics](../wiki/Generics) / Transform

# Transform

Copies the chosen effect onto each target the activity hits, or each target when it has no attack. The effect can
swap the target's images and grant items while it lasts.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `transform` | activity | `activityRollFinished` |

## Options

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Effect**<br>`effect` | Select Effect |  | Effect on this item copied onto the affected targets. |
| **Check Saves**<br>`checkSaves` | On/Off | On | Only targets that failed the save are affected. |
| **Granted Items**<br>`items` | Documents |  | Items given to each affected target for as long as the effect lasts. |

### Visuals

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Token Image**<br>`tokenImg` | File |  | Token image the effect gives the target. Empty keeps the current image. |
| **Portrait Image**<br>`avatarImg` | File |  | Portrait image the effect gives the target. Empty keeps the current image. |
| **Image Priority**<br>`imgPriority` | Number | `50` | Priority of the image changes against other effects that change images. |

## Used by

<details><summary>5 CPR items</summary>

[Bite (Wolf or Hybrid Form Only) (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2024/Bite__Wolf_or_Hybrid_Form_Only__I1FUGu4wAB7kTDl1.json), [Shifting: Beasthide (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Shifting__Beasthide_mS2zdZtSCA9MTXjr.json), [Shifting: Longtooth (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Shifting__Longtooth_YXa7ZDHLcLAUf85h.json), [Shifting: Swiftstride (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Shifting__Swiftstride_xgDqJNjImmTf2f9R.json), [Shifting: Wildhunt (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Shifting__Wildhunt_oCFqAJeYlbqUYaFH.json)

</details>
