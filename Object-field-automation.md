We are making strides to automate the filling-in of certain object fields in Legacies. This helps free up developer time by getting busy-work out of the way, and allows us to maintain perfectly accurate standards where we want them. The sections below describe the fields that we have automated.

## Units

### Level
Unit levels are determined based on a complex formula involving hit points, movement type, attack type, and other elements. This ensures that units give appropriate amounts of experience for their strength.

### Gold bounty awarded
Gold bounty is determined based primarily on unit levels, and is further modified by maximum health. This ensures that creeps give appropriate amounts of gold for their strength/

### Tooltip - extended
Tooltips are composed based on a large number of fields, including but not limited to Units Trained, Researches Available, and Abilities known. This ensures that unit tooltips provide useful and accurate information to the player, in a format that is completely consistent between units.

Developers still control one aspect of the tooltip, which is the first line. This should be used for either flavour, or to describe the core functionality of the unit.

## Researches

### Tooltip
Research Tooltips are based on the research name, so the Tooltip for "Storm Crow Form" becomes "Research Storm Crow Form".