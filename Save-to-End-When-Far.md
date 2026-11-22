[Generics](../wiki/Generics) / Save to End When Far

# Save to End When Far

Rolls a save activity from the effect's source item against the affected creature when it ends its turn far from the
source. A successful save removes the effect.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `saveToEndWhenFar` | effect | `actorTurnEnd` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Distance**<br>`distance` | Number | `30` | The save is offered only when the creature ends its turn farther than this from the effect's source. |
| **Roll Activity**<br>`rollActivity` | Activity |  | Save activity on the source item rolled at the end of the creature's turn. A success removes this effect. |

## Used by

<details><summary>1 CPR item</summary>

[Channel Divinity: Dreadful Aspect (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Channel_Divinity__Dreadful_Aspect_q19ydYJfB9YKns3r.json)

</details>
