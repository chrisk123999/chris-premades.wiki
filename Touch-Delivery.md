[Generics](../wiki/Generics) / Touch Delivery

# Touch Delivery

Delivers the actor's next touch spell through one of their summons, spending that summon's reaction. Using the
activity gives the actor an effect that removes the range limit on its attacks. The summon in range closest to the
spell's target carries it.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `touchDelivery` | activity | `activityRollFinished` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Summon Identifier**<br>`summonIdentifier` | Text |  | Summons with this identifier deliver the spell. Leave blank to use summons created by this item. |
| **Range**<br>`range` | Number | `100` | Maximum distance in feet between the caster and the summon that delivers the spell. |
| **Ends After**<br>`specialDuration` | Choice | `1Attack` | The delivery ends after the actor's next attack or next spell. Choices: Next Attack, Next Spell. |

## Used by

<details><summary>3 CPR items</summary>

[Find Familiar (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2024/Find_Familiar_XCcUasyN7iXawQuF.json), [Flock of Familiars (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-spells-2014/Flock_of_Familiars_jQ5kWJqBIjWMN1f6.json), [Heart of Homunculus Servant (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Heart_of_Homunculus_Servant_qNuWsSSRBh6SwrYm.json)

</details>
