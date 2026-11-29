[Generics](../wiki/Generics) / Sound Effects

# Sound Effects

Plays chosen sounds when the item is used, when its attack is rolled, when the attack hits, misses or crits, and when
its damage is rolled. Sequencer database paths play only while their module is installed.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `soundEffects` | item | `itemPreambleComplete`, `itemAttackRollComplete`, `itemDamageRollComplete` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Use Sound**<br>`useSound` | File |  | Sound played when the item is used. |
| **Attack Sound**<br>`attackSound` | File |  | Sound played when the attack is rolled. |
| **Hit Sound**<br>`hitSound` | File |  | Sound played when the attack hits. |
| **Miss Sound**<br>`missSound` | File |  | Sound played when the attack misses. |
| **Critical Sound**<br>`critSound` | File |  | Sound played on a critical hit. |
| **Damage Sound**<br>`damageSound` | File |  | Sound played when the damage is rolled. |
| **Sound Volume**<br>`soundVolume` | Number | `0.8` | Volume of the sound. |
