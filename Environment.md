[Generics](../wiki/Generics) / Environment

# Environment

Applies environment effects to tokens in this scene, level or region, and removes them once the token is in no
matching area. Underwater and No Air start Holding Breath unless the creature can breathe there, and Breathable Air in
any overlapping area cancels that. Extreme Cold and Extreme Heat call for a Constitution save at a set interval of
world time, and Extreme Heat grants a Drink Water item that skips the next heat save.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `environment` | scene, level, region | `sceneMoved`, `levelMoved`, `enter`, `left`, `entered`, `exited`, `sceneCombatStart`, `levelCombatStart`, `regionCombatStart` |

## Options

### Behavior

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Environments**<br>`environments` | Choices |  | Environments this area has. Tokens inside get the matching effects. Choices: Underwater, No Air, Breathable Air, Extreme Cold, Extreme Heat, High Altitude. |
| **Timing**<br>`timing` | Choice | `always` | Affect tokens in this area at all times, or only while they are in combat. Choices: Always, Combat. |
| **Cold Save Exemptions**<br>`coldIdentifiers` | Select Identifiers |  | Identifiers of equipped items or effects that make the creature succeed on Extreme Cold saves. |
| **Heat Save Exemptions**<br>`heatIdentifiers` | Select Identifiers |  | Identifiers of equipped items or effects that make the creature succeed on Extreme Heat saves. |
| **Heat Save Disadvantage**<br>`heatDisadvantageIdentifiers` | Select Identifiers |  | Identifiers of equipped items or effects that give disadvantage on Extreme Heat saves, such as heavy clothing. |

### Homebrew

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Save Interval**<br>`saveInterval` | Number | `3600` | Seconds of world time between Extreme Cold or Extreme Heat saves. A combat round is 6 seconds. |
| **Extreme Cold: DC**<br>`coldDC` | Number | `10` | DC of the Extreme Cold save. |
| **Extreme Heat: First DC**<br>`heatDC` | Number | `5` | DC of the first Extreme Heat save. |
| **Extreme Heat: DC Increase**<br>`heatDCIncrease` | Number | `1` | Added to the Extreme Heat DC for each save after the first. |
| **Extreme Heat: Disadvantage Armor**<br>`heatArmorTypes` | Choices | `medium`, `heavy` | Creatures wearing armor of these types have disadvantage on the Extreme Heat save. |
| **Exhaustion on a Failed Save**<br>`exhaustion` | Number | `1` | Exhaustion levels a failed Extreme Cold or Extreme Heat save gives. |
