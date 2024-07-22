## Icons
Icons have a lot of rules: active icons must have a border, passive icons must not, and every icon must have a disabled version. Get full information here: https://docs.google.com/document/d/1_-9x_nqQFD3uISg7NlnpytD3nN_4OzWStjZiC866LgM/edit?usp=sharing

You can't use an icon if it's already used for something else, so often you'll need to download a new icon. Try here: https://www.hiveworkshop.com/repositories/icons.541/

You can use any image you find as an icon, as long as you can provide credits. ButtonManager can be used to convert images to icons, found here: https://www.hiveworkshop.com/threads/button-manager-v1-8-2.116280/

Abilities that offer both activation and deactivation, like Immolation, require unique yet interconnected icons for each state. This approach ensures visual clarity and differentiation however as this is hard to achieve, you'll often need to use ButtonManager to swap the colours of your chosen icon instead. A short guide can be found here: https://docs.google.com/document/d/1_-9x_nqQFD3uISg7NlnpytD3nN_4OzWStjZiC866LgM/edit?usp=sharing

You can view every icon in World of Warcraft here, if you need an easy source: https://www.wowhead.com/icons

## Abilities
Keeping abilities consistent and clear is key to making Warcraft: Legacies easy to understand.
1. Abilities should thematically fit the unit they're on; you wouldn't expect to see a Footman with a healing ability.
2. An ability's mechanics must correlate with the theme of the ability. For instance, holy-themed abilities should involve healing or supporting, while fire themed abilities should involve direct damage and damage over time.
3. Abilities with identical mechanics must have identical names and icons. They _may_ have different visual effects, but avoid it if possible. 
4. Abilities with different mechanics must have different names and icons.
5. Buffs applied by abilities must share the same name and icon as the applying ability, _unless_ the ability's tooltip specifically calls out that it applies a different buff. For instance, abilities that stun can apply Stunned, while abilities that cripple can apply Cripple.

Many of these rules may be unintuitive to long-time Warcraft III players, as map developers tend to prioritize flavour over gameplay clarity. We are simply putting in an extraordinary level of effort.

## Unit and building names
We must maintain a consistent writing style when determining the names for units, buildings, and spells. These are as follows:

1. Use the name to communicate both the flavour and mechanics of the object.
2. If it is our version of a vanilla WC3 object, keep the original name when it does not directly conflict with any of the other guidelines.
3. Keep names brief and clear, preferring to use one or two words not including “of”, “the”, or “and”. E.g. "Aviary" is better than "Wildhammer Aviary" as the former communicates the flavour and function of the building adequately.
4. Unit names must be unique. Building names _should_ be unique, but this is less important.

## Building extended tooltips
Building extended tooltips should be used to succinctly communicate the function of the building, followed by what it trains, what it researches, what it casts, and what it upgrades to. It should not be used to communicate flavour; the name and appearance of the building should be completely sufficient for that. A good example of a building tooltip, without the formatting and colouring we would normally use in-game, is as follows:

```
Primary troop production building.
Trains: Space Marine, Psyknight, Barbarian
Researches: Strongmen, Big Swords
```