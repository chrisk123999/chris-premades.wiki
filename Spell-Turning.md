[Generics](../wiki/Generics) / Spell Turning

# Spell Turning

Gives the owner advantage on saves against single-target spells. On a success against a spell of the configured level
or lower, the caster makes its own save against the spell.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `spellTurning` | item | `targetPreambleComplete`, `targetSavesComplete` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Save Advantage**<br>`advantage` | On/Off | On | Advantage on saves against a spell that targets only the owner and creates no area. |
| **Turn on Caster**<br>`targetCaster` | On/Off | On | When the owner succeeds on that save, the spell targets its caster instead, who makes its own save against the spell's DC. |
| **Spell Level**<br>`spellLevel` | Number | `7` | Spells above this level are not turned. |

## Used by

<details><summary>1 CPR item</summary>

[Spell Turning (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-monster-features-2014/Spell_Turning_RtMmm46BLXDzCGrI.json)

</details>
