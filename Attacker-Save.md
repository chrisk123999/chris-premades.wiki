[Generics](../wiki/Generics) / Attacker Save

# Attacker Save

When a creature of the chosen types attacks the effect's bearer, it rolls the save activity first. On a failure it
must choose another target in range, or the attack misses. On a success it gains the immunity effect and its attacks
are no longer checked while that lasts.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `attackerSave` | effect | `targetTargeting` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Save Activity**<br>`saveActivity` | Activity |  | The save the attacker rolls before attacking the bearer. |
| **Creature Types**<br>`creatureTypes` | Choices |  | Only attackers of these creature types roll. Empty checks every attacker. |
| **Immunity Effect**<br>`immunityEffect` | Select Effect |  | Applied to an attacker that succeeds, which then attacks freely while it lasts. |
| **Consume Uses**<br>`consumeUses` | On/Off | Off | The attacker rolls only while the save activity has uses, and each roll spends one. |

## Used by

<details><summary>2 CPR items</summary>

[Nature's Sanctuary (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Nature_s_Sanctuary_2b5ltJNXLlAThFy9.json), [Unbreakable Majesty (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Unbreakable_Majesty_K05EFl9SLo0BYx2C.json)

</details>
