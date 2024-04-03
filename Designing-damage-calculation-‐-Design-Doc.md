**_Design Doc_**

This page is a design document about the damage calculation to use in the game.

It will include details about things that go into the calculation like armour types, damage types and more.

# Damage calculation

On the 3rd of April 2024 we decided to go with the following setup:

- All entities that can attack have 3 types of attack: `Normal`, `Siege` and `Magic`.
- All entities that can be attacked have one of 2 types of armour: `Normal` or `Siege` (and only one).
- All entities that can either attack or be attacked have an elemental affinity.
  - Elemental affinities have a rock-paper-scissor relationship.
  - The magic damage of the attacker is modified by the relation between their elemental affinity and the defender's elemental affinity.
    - (For instance, fire gives more damage to nature, but gives less damage to water).
- When an attacker attacks, they use `Normal` damage and `Magic` damage against defenders with `Normal` armour.
- When an attacker attacks, they use `Siege` damage and `Magic` damage against defenders with `Siege` armour.
- Only magic damage is modified by elemental affinity.

The damage calculation is: `attack damage + (magic damage * elemental modifier)`

Attack damage is either `Normal` or `Siege` damage depending on the type of armour the defender has.
And the armour is currently just a type (indicating which attack damage is used). It has no value.

Example:

The attacker, a spear unit has: 5 `Normal` damage, 2 `Siege` damage and 3 `Magic` damage and the `Fire` element affinity.
The defender, a priest unit, which has: `Normal` armour type and the `Water` element affinity.

If `Fire` deals 50% damage to `Water` the calculation would be:
`5 + (3 * 0.5) = 6.5 damage`

Currently health is defined as a whole number (integer), so this would result in 6 damage taken.

If the defender is, a building, which has: `Siege` armour type and the `Nature` element affinity.
`Fire` could deal 200% damage to `Nature`. The calculation using the same spear unit attacker would be:
`2 + (3 * 2) = 8 damage`

## Element affinities

- Fire ( > Nature)
- Water ( > Fire)
- Nature ( > Earth)
- Earth ( > Light)
- Darkness ( > Water)
- Light ( > Dark)

## Attack types

- Normal (used against normal armour)
- Siege (used against siege armour)
- Magic (used against all armour types)

## Armour types

For now, armour is just a type and doesn't have a value.
If a unit is stronger, it should have more health.

- Normal
- Siege

# Inspirations

There is inspiration to be found from other RTS games.

- **Warcraft 3** damage calculation can be found here: https://classic.battle.net/war3/basics/armorandweapontypes.shtml
- **Age of Empires 2** (and others) damage calculation can be found here: https://ageofempires.fandom.com/wiki/Attack

Some of the main differences between the two above are:

- In AOE, entities can have more than one armour type (for instance both melee armour and pierce amour).
- In Warcraft 3 there are a lot more attack types and armour types.
- In AOE, height difference is also taken into account, but our game will not have different elevations.