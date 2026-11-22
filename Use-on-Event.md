[Generics](../wiki/Generics) / Use on Event

# Use on Event

Uses the activity after a rest or at the start or end of its owner's turn. Nothing happens when the activity's costs
cannot be paid. Turn events skip an incapacitated owner.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `useOnEvent` | activity | `actorShort`, `actorLong`, `actorTurnStart`, `actorTurnEnd` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Events**<br>`events` | Choices |  | Use this activity after these events. Short Rest also fires after a long rest. Choices: Short Rest, Long Rest, Start of Turn, End of Turn. |
| **Recovery Condition**<br>`poolCondition` | Choice |  | Only use this activity when the items whose uses it recovers are in this state. Choices: None, All Empty, Any Spent. |
| **Prompt to Use**<br>`confirm` | On/Off | Off | Ask the owner before the activity is used. |

## Used by

<details><summary>13 CPR items</summary>

[Adventurer's Atlas (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Adventurer_s_Atlas_c23cwFq0WApxzo4P.json), [Cartomancer: Hidden Ace - Imbue Card (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Cartomancer__Hidden_Ace___Imbue_Card_UEjN0mYb2hkxSiRk.json), [Death's Friend (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Death_s_Friend_6d9uWN0o0QFvU9Oh.json), [Experimental Elixir (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Experimental_Elixir_Pd1PlEXUnrID2Cyo.json), [Heroic Warrior (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Heroic_Warrior_AI3PBh0JFTIHJQvI.json), [Planar Wanderer: Planar Adaptation (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Planar_Wanderer__Planar_Adaptation_tnKromhjApRdeaU5.json), [Resolution of the Syndicate (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Resolution_of_the_Syndicate_85iExIOsoEafGVkU.json), [Resourceful (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Resourceful_rnFc3lqDNzVzInAb.json), [Soul of Artifice (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Soul_of_Artifice_I5bce8uu655QHdTY.json), [Vampire's Plaything (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Vampire_s_Plaything_9ZHHgaUCwie4roxa.json), [Whispering Aura (Mind Flayer Only) (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-automation-items/Whispering_Aura__Mind_Flayer_Only__WHiMmnT8JeU1fmrp.json), [Whispers of the Dead (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Whispers_of_the_Dead_6bamCENAFkBEMqUs.json), [Wicker Token (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Wicker_Token_i55bQIF2LnwFS02u.json)

</details>
