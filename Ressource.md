# Motivation

Ressources can be picked up by Pawns and carried to their destination.

# User-Relevant Getters

There is _plenty_ of more getters that can be used for level validation, but they very certainly not relevant in game, so they are not listed here.

| Name               | Type                     | Comment                                   |
| ------------------ | ------------------------ | ----------------------------------------- |
| x                  | number                   | Position on the Grid                      |
| y                  | number                   | Position on the Grid                      |
| name               | "gold" \| "meat" \| "wood" |                                           |
| isBeingHeld        | boolean                  |                                           |
| heldBy             | [Pawn](https://github.com/MilanFox/By-Royal-Decree/wiki/Pawn) \| undefined                    | Pointer to the Pawn instance holding it   |