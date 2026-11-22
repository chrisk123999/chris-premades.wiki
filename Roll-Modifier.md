[Generics](../wiki/Generics) / Roll Modifier

# Roll Modifier

Adds dice modifiers to the d20 of a roll, with one variant each for ability checks, saving throws, skill checks and
tool checks. The roll is rerolled with the new modifiers, so its dice change. Modifiers already on the roll are skipped.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| **Check Modifier**<br>`checkModifier` | effect, item | `actorBonus` |
| **Save Modifier**<br>`saveModifier` | effect, item | `actorBonus` |
| **Skill Modifier**<br>`skillModifier` | effect, item | `actorBonus` |
| **Tool Modifier**<br>`toolModifier` | effect, item | `actorBonus` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Modifiers**<br>`modifier` | Text |  | Comma-separated dice modifiers (e.g. x, min1, kh1). |
| **Abilities**<br>`ability` | Choices |  | Only modify rolls that use these abilities. Leave empty to allow every ability. |
| **Skills**<br>`skill` | Choices |  | Only modify checks with these skills. Leave empty to allow every skill. *`skillModifier` only.* |
| **Tools**<br>`tool` | Choices |  | Only modify checks with these tools. Leave empty to allow every tool. *`toolModifier` only.* |
