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


# Inspirations

There is inspiration to be found from other RTS games.

- **Warcraft 3** damage calculation can be found here: https://classic.battle.net/war3/basics/armorandweapontypes.shtml
- **Age of Empires 2** (and others) damage calculation can be found here: https://ageofempires.fandom.com/wiki/Attack

Some of the main differences between the two above are:

- In AOE, entities can have more than one armour type (for instance both melee armour and pierce amour).
- In Warcraft 3 there are a lot more attack types and armour types.
- In AOE, height difference is also taken into account, but our game will not have different elevations.

# Ideas

## Element affinities

Each unit and building has an affinity for a specific element.
This affinity plays into the effectiveness of damage given that is related to an element, for instance fire attacks are more effective against units with ice affinity.

It is not decided that the elements should be water, fire etc. It could also be "Calm", "Anger" and such.

Besides being used for damage calculations, having buildings with certain affinities could lead to different global effects, available spells or other such things.

# Element affinities

_Following brainstormed with ChatGPT:_

- Calm (Water): Represents peace, serenity, and stability. Units or buildings with this affinity could have defensive or healing abilities, reflecting the soothing and restorative nature of calm.

- Anger (Fire): Symbolizes aggression, passion, and energy. This affinity could grant units or buildings increased attack power or destructive capabilities, echoing the volatile and consuming aspect of anger.

- Joy (Light/Air): Associated with happiness, lightness, and inspiration. This element could boost speed, creativity, or resource generation, reflecting the uplifting and energizing effects of joy.

- Sadness (Ice/Earth): Reflects loss, contemplation, and resilience. Affinities with sadness could lead to abilities that slow down enemies, fortify defenses, or regenerate over time, symbolizing the enduring and reflective qualities of sadness.

- Fear (Shadow/Darkness): Embodies uncertainty, caution, and adaptability. Units or buildings with fear affinity might specialize in stealth, evasion, or debuffing enemies, capturing the elusive and unpredictable nature of fear.

- Surprise (Electricity): Stands for unpredictability, innovation, and change. This element could offer random or highly variable effects, encouraging adaptive tactics and representing the shock and awe of surprise.

- Anticipation (Metal/Technology): Represents preparation, expectation, and strategy. Affinities might include preemptive strikes, buffs, or setting traps, embodying the strategic planning and readiness associated with anticipation.

# Attack types & Armour types

