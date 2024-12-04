# Motivation

Tiles are the terrain items, the map is made out of. Your controllable entities can "see" them and make informed decisions based on that information.

# Exception

Only Land-Tiles are defined. Game-Logic-Wise "Water" is the absence of a land tile. That means on "feel()" a ocean tile will return as "undefined".

# User-Relevant Getters

There is _plenty_ of more getters that can be used for level validation, but they very certainly not relevant in game, so they are not listed here.

| Name               | Type                     | Comment                                   |
| ------------------ | ------------------------ | ----------------------------------------- |
| x                  | number                   | Position on the Grid                      |
| y                  | number                   | Position on the Grid                      |
| name               | "grass" \| "sand"        | more coming...                            |