[Generics](../wiki/Generics) / Condition Auto Save

# Condition Auto Save

Makes the actor automatically succeed on saving throws against activities that apply one of the chosen conditions, or
against activities with one of the chosen identifiers. The save's minimum result is raised to its success value. With
Mode set to Advantage, those saves have advantage instead.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `conditionAutoSave` | item | `actorTargetSituational` |

## Options

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Conditions**<br>`conditions` | Choices |  | Saves against activities that apply one of these conditions succeed automatically. |
| **Saving Throws**<br>`abilities` | Choices |  | Only these saving throws trigger. Leave empty for all. |
| **Mode**<br>`mode` | Choice | `succeed` | Whether the save succeeds automatically or is rolled with advantage. Choices: Succeed, Advantage. |
| **Magical**<br>`magical` | On/Off | Off | Only trigger against spells and magical items. |
| **Display**<br>`display` | On/Off | On | Roll this item when it triggers. |

### Homebrew

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Activity Identifiers**<br>`activityIdentifiers` | Select Identifiers |  | Also trigger on saves against activities with these identifiers. |

## Used by

<details><summary>12 CPR items</summary>

[Awakened Mind (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Awakened_Mind_OwPpQ85yamgHHeJM.json), [Sure-Footed (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Sure_Footed_XTc2p8ReagCqta4a.json), [Turn Immunity (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Turn_Immunity_CI6wGIzoR3r3s1LO.json), [Turn Immunity (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Turn_Immunity_D6MlALjwJAl45LHp.json), [Turn Immunity (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Turn_Immunity_GQRwzVHjnPTcYrST.json), [Turn Immunity (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Turn_Immunity_O96W7ICsAzS04LB1.json), [Turn Immunity (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Turn_Immunity_ZbbqN2gb5dQSjrEL.json), [Turn Resistance (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Turn_Resistance_KHFuUv3BSOLJLHUP.json), [Turn Resistance (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Turn_Resistance_RFUAOr4R23VSruVU.json), [Turn Resistance (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Turn_Resistance_l5qxqIV490AopT3X.json), [Turning Defiance (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Turning_Defiance_IIUkmXbce8srIzcQ.json), [Turning Immunity (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Turning_Immunity_TDb8AjwjVSybjAdF.json)

</details>
