# The tavern is built from modular rooms, not by hand

Customers is a build-your-own-shop mod, but in Customers: Roguelike players never build the tavern structure themselves. Each new Room Type in the Draft adds a pre-furnished Room in a fixed-size cell, and players choose an empty cell next to an existing Room to put it in. Players can only place Furnishings inside Rooms, and they can't leave the Plot. We chose this so each Draft pick changes the tavern in a visible way, and so every team's tavern stays a predictable size that fits the tavern world's Lot spacing. Freeform building would have needed protection rules, a block budget and uneven-terrain handling.

## Considered Options

- **Freeform building inside a growing plot**: rejected because Draft picks wouldn't visibly change the tavern, and plot growth onto real terrain was messy.
- **Sized rooms (1x1, 1x2, 2x2 cells)** and **doorway-snapped freeform rooms**: deferred. Same-size cells are simplest to place and preview.

## Consequences

- Rooms are kept when a Run ends, so drafting a Dish whose Room Type is already built adds no new Room.
- Customers and suppliers walk in from the Street, so every Lot needs a Street outside the Plot wall.
