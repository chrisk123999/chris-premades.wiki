[Generics](../wiki/Generics) / Remove DDBI Extras

# Remove DDBI Extras

Deletes items from the specified list of identifiers when the attached item is munched, catkitted or added to a character.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `removeDDBIExtras` | item | `created`, `medkit`, `munched` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Identifiers**<br>`identifiers` | Select Identifiers |  | Find and delete items with these identifiers when this item is created, munched, or catkitted. |
| **Item Type**<br>`type` | Choice | `feat` |  |
| **Cautious**<br>`cautious` | On/Off | On | Skip deleting any matching items that do not have `flags.ddbimporter`. |

## Used by

<details><summary>2 CPR items</summary>

[Divine Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Divine_Strike_vUGo1L0bAft8OO3Y.json), [Primal Strike (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Primal_Strike_oHu2YXhrtKVpNNCU.json)

</details>
