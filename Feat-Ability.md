[Generics](../wiki/Generics) / Feat Ability

# Feat Ability

Uses the ability chosen in a feat's Ability Score Improvement for the item's save DCs, attack rolls and cast spells.
The choice is read from the item, the feature that granted it, or the feat it is part of. Without a recorded choice,
save DCs keep their formula and attacks and spells use the highest listed ability.

| Identifier | Bound on | Runs on |
| --- | --- | --- |
| `featAbility` | item | `created`, `medkit`, `munched` |

## Options

| Option | Type | Default | Description |
| --- | --- | --- | --- |
| **Abilities**<br>`abilities` | Choices |  | Abilities the feat chooses between. The ability picked in the feat's Ability Score Improvement sets save DCs, attack rolls and cast spells. Without a recorded pick, save DCs keep their formula and the others use the highest listed ability. |

## Used by

<details><summary>16 CPR items</summary>

[Ember of the Fire Giant: Searing Ignition (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Ember_of_the_Fire_Giant__Searing_Ignition_gr1I3tg2yO635GSp.json), [Fury of the Frost Giant: Frigid Retaliation (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Fury_of_the_Frost_Giant__Frigid_Retaliation_sfLeYRES3mMr0wkD.json), [Keenness of the Stone Giant: Stone Throw (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Keenness_of_the_Stone_Giant__Stone_Throw_LEAg0ZsOR7p00Kai.json), [Scion of the Outer Planes (Chaotic Outer Plane) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Scion_of_the_Outer_Planes__Chaotic_Outer_Plane__NOB3ikRWhQeVnJkn.json), [Scion of the Outer Planes (Evil Outer Plane) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Scion_of_the_Outer_Planes__Evil_Outer_Plane__VsUfZOMGdvDfWSSG.json), [Scion of the Outer Planes (Good Outer Plane) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Scion_of_the_Outer_Planes__Good_Outer_Plane__rkuKvTH9dDNieHN6.json), [Scion of the Outer Planes (Lawful Outer Plane) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Scion_of_the_Outer_Planes__Lawful_Outer_Plane__kAgbINLTbnhJx8hK.json), [Scion of the Outer Planes (The Outlands) (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Scion_of_the_Outer_Planes__The_Outlands__gRjrLPFDosLFOCX0.json), [Soul of the Storm Giant: Maelstrom Aura (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Soul_of_the_Storm_Giant__Maelstrom_Aura_N6x79fZQfmxBuwPO.json), [Spellfire Spark (2024)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Spellfire_Spark_cU1ZMfiTcsbYeQPy.json), [Strike of the Giants: Cloud Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Cloud_Strike_3kzG1TMjk683v2bf.json), [Strike of the Giants: Frost Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Frost_Strike_hCMYXmlMsRAazn0a.json), [Strike of the Giants: Hill Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Hill_Strike_BN5lfqWOvlppO1Pn.json), [Strike of the Giants: Stone Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Stone_Strike_UZOs39Rtmb1csIW8.json), [Strike of the Giants: Storm Strike (2014)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2014/Strike_of_the_Giants__Storm_Strike_U5CgK64iVf7sZrxZ.json), [Telekinetic: Shove (All)](https://github.com/chrisk123999/chris-premades/blob/main/packData/cpr-features-2024/Telekinetic__Shove_QkY5tz2NibBrQrt7.json)

</details>
