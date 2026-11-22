[Generics](../wiki/Generics) / Stored Item

# Stored Item

When the item is used, creates the item or creatures it stores, such as the contents of a patch or card. The contents
live in `flags.cat.storedItem`: the `uuid` of an item or actor, plus `quantity` and `updates` for an item, or `count`
for creatures. Creatures are summoned and placed near the user's token.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `storedItem` | item | `itemRollFinished` |

## Used by

<details><summary>2 CPR items</summary>

[Miscellany Card (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Miscellany_Card_13rU1ZC6Pqo6qJXC.json), [Patch (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Patch_Xx2uOPcRD175YNUq.json)

</details>
