**_Design Doc_**

Elemental Affinities are affinities that each unit and building in the game has.

They affect the damage calculation between units besides attack type and armour type.

They can also affect other things, like global buffs, available spells and more.
More brainstorming, ideas and descriptions below.

# Elements

Elements are not the classical `Fire`, `Water` etc. but rather feelings that can encompass things like fire, but also more.

Elements have a rock-paper-scissor like relationship, where they each have strengths and weaknesses against the other elements.
This plays into damage calculations.

_Following brainstormed with ChatGPT:_

- Calm (Water): Represents peace, serenity, and stability. Units or buildings with this affinity could have defensive or healing abilities, reflecting the soothing and restorative nature of calm.

- Anger (Fire): Symbolizes aggression, passion, and energy. This affinity could grant units or buildings increased attack power or destructive capabilities, echoing the volatile and consuming aspect of anger.

- Joy (Light/Air): Associated with happiness, lightness, and inspiration. This element could boost speed, creativity, or resource generation, reflecting the uplifting and energizing effects of joy.

- Sadness (Ice/Earth): Reflects loss, contemplation, and resilience. Affinities with sadness could lead to abilities that slow down enemies, fortify defenses, or regenerate over time, symbolizing the enduring and reflective qualities of sadness.

- Fear (Shadow/Darkness): Embodies uncertainty, caution, and adaptability. Units or buildings with fear affinity might specialize in stealth, evasion, or debuffing enemies, capturing the elusive and unpredictable nature of fear.

- Surprise (Electricity): Stands for unpredictability, innovation, and change. This element could offer random or highly variable effects, encouraging adaptive tactics and representing the shock and awe of surprise.

- Anticipation (Metal/Technology): Represents preparation, expectation, and strategy. Affinities might include preemptive strikes, buffs, or setting traps, embodying the strategic planning and readiness associated with anticipation.

# Brainstorming and ideas

## Global buffs based on building elemental affinities

If each building has an elemental affinity it could be interesting to play with a global buff being applied to buildings/units depending on which affinity is predominant on the team.

So the total amount of elemental affinities for buildings are tallied up, for instance `Calm: 4, Anger: 2, Fear: 6`. This results in `Fear` being predominant and all units and buildings for the whole team gets a buff related to `Fear`.

This would result in the players on a team having to discuss which buff might be more beneficial for them as a whole at any given moment.
Perhaps players can disable buildings to remove them from the tally to skip the scales temporarily.

A buff might also first be applied when a total of X buildings have been built, or something like this. Or maybe this is a research to enable elemental affinity buffs.

## Spells

A bit like how spells work in Songs of Conquest, the player can have spells available based on the elemental affinity of their buildings.

A spell like `Minor Fireball` could be unlocked, when having built 5 `Anger` buildings (just an example).
Other spells might require building a mix of buildings with different affinities to gain access to them.