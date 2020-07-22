## TOC
- [Entities](#entities)
- [Components](#components)
- [Behaviors](#behaviors)
- [Environment](#environment)



## World

The **World** a collection of **Entities** (`items`) that act within it, offering helper methods to manage those entities. A [Grid](https://github.com/skrolikowski/2d-platformer/blob/master/src/world/grid/grid.lua) is used for broad-phase collision detection.

####Methods

| Name                         | Does...                                      |
| ---------------------------- | -------------------------------------------- |
| `add(item)`                  | Adds new entity to world.                    |
| `remove(item)`               | Removes existing entity from world.          |
| `update(item, cx, cy, w, h)` | Updates the entity's position and dimension. |
| `move(item, nextPos)`        | Move entity to desired position.             |



#### Query World

| Name                               | Search by...                                                 |
| ---------------------------------- | ------------------------------------------------------------ |
| `queryPoint(x, y, cb)`             | `x, y`-position.                                             |
| `querySegment(x1, y1, x2, y2, cb)` | Line segment between `x1, y1`, `x2, y2`.                     |
| `queryBounds(bounds, cb)`          | Axis-aligned bounding box `bounds`.                          |
| `queryScreen(cb)`                  | Visible area of screen.                                      |
| `queryWorld(cb)`                   | Entire world.                                                |
| `queryContacts(item, dx, dy, cb)`  | Axis-aligned bounding box of entity projected into `dx, dy`. |

####Events

| Name             | When...                                       |
| ---------------- | --------------------------------------------- |
| `onContact(con)` | Contact is made between two willing entities. |



## Entities

## Components
Components make up an **Entity**'s attributes. Each component will add additional attributes and helper functions to manage those attributes. Zero to many components can be added per **Entity**.


> Using [Modern](https://github.com/skrolikowski/modern) for a pseudo-OOP and [Mixin](https://en.wikipedia.org/wiki/Mixin) support. Sort of like [Entity Component Systems](https://en.wikipedia.org/wiki/Entity_component_system).

| Name          | Does...                                    | Attributes...                          |
| ------------- | ------------------------------------------ | -------------------------------------- |
| **Axis**      | Give sense of direction.                   | `axis`, `facing`                       |
| **Crouch**    | Holds crouching flag.                      | `isCrouching`                          |
| **Velocity**  | Allows for updating entity position.       | `speed`,  `vel`                        |
| **Contact**   | Detects other entities in contact.         | `isOnGround`,  `isOnWall`, `isOnLedge` |
| **Detection** | Detects other entities in arc/distance.    | `isInRange`, `isInSight`               |
| **Health**    | Entity has health and can be extinguished. | `hp`, `isDead`                         |
| **Transform** | Holds entity position and dimensions.      | `_pos`, `_width`, `_height`            |

> All flags start with the prefix `is`.

##Systems

| Name         | Does...                                               | Component(s)                 |
| ------------ | ----------------------------------------------------- | ---------------------------- |
| **Movement** | Updates entity `pos` based on `vel` and other forces. | Axis, Velocity               |
| **Gravity**  | Applies gravity force to entity.                      | Velocity                     |
| **Debug**    | Draws entity bounds.                                  |                              |
| **State**    | Records current state based on all flags.             |                              |
| **Resize**   | Resizes entity bounds.                                | Transform                    |
| **Health**   | Updates entity health points, detects death.          | Health, Transform (for draw) |
| **Crouch**   |                                                       | Crouch, Transform            |
|              |                                                       |                              |



## Behaviors
Each behavior has two required methods:
- `pass()` - passing conditions required to execute behavior
- `execute()` - behavior commands

While **Components** apply attributes to **Entities**, **Behaviors** will act on those attributes given certain criteria. These criteria can be:
- Does the **Entity** have the attributes? (e.g. **Components**)
- Have the condition been met to execute the behavior? (e.g. `pass() == true`)

> <small>Behaviors ideas inspired by [Build A Bad Guy Workshop by Garret Bright](https://www.gamasutra.com/blogs/GarretBright/20140422/215978/Build_a_Bad_Guy_Workshop__Designing_enemies_for_retro_games.php).</small>

#### List of Behaviors

Every behavior has timer capabilities thanks to [hump.timer](https://hump.readthedocs.io/en/latest/timer.html) (`t` is used to give general sense of time).

| Name          | Does...                                                      | If..                 | Component(s)      | Preview                                                      |
| ------------- | ------------------------------------------------------------ | -------------------- | ----------------- | ------------------------------------------------------------ |
| **Patrol**    | Walk for `t`, pause for `t`.                                 | --                   | Axis, Move        | ![](https://github.com/skrolikowski/2d-platformer/blob/master/res/wiki/patrol.gif?raw=true) |
| **Sinwave**   | Move in sine wave fashion.                                   | --                   | Axis, Move        |                                                              |
| **Bounce**    | Reverse direction.                                           | `ledge/wall` contact | Axis, Contact     |                                                              |
| **Gravity**   | Applies gravity                                              | --                   | Axis, Move, Jump  |                                                              |
| **Slingshot** | Project in `angle` + `range` for `t`, then return to original `pos`. | detects `target`     | Axis, Detection   |                                                              |
| **Alert**     | Alerts nearby allies to presense of `target`.                | detects `target`     | Detection         |                                                              |
| **Revive**    | Revive oneself after `t`.                                    | is dead              | Life              |                                                              |
| **Regen**     | Regain HP at `hp/dt `for `t`.                                | `hp < maxHP`         | Life              |                                                              |
| **Attack**    | Attack identified `target`                                   | detects `target`     | Attack, Detection | ![](https://github.com/skrolikowski/2d-platformer/blob/master/res/wiki/attack.gif?raw=true) |



| `pass()` | `excute()`                                                   |                                                              |
| :------- | :----------------------------------------------------------- | ------------------------------------------------------------ |
| Always.  | Walk for an amount of time, pause for an amount of time, then repeat.. (reverse direction upon **wall** or **ledge**). | ![](https://github.com/skrolikowski/2d-platformer/blob/master/res/wiki/patrol.gif?raw=true) |

### Attack

| `pass()`     | `excute()`                                                   |                                                              |
| :----------- | :----------------------------------------------------------- | ------------------------------------------------------------ |
| Has a target | Attack identified target until *conditions are met. (*conditions undetermined as of yet) | ![](https://github.com/skrolikowski/2d-platformer/blob/master/res/wiki/attack.gif?raw=true) |

### Slingshot
| `pass()`     | `excute()`                                                   |      |
| :----------- | :----------------------------------------------------------- | ---- |
| Has a target | Fling oneself in at an arc and direction, and then returning to it's original position. |      |

## Environment

### Platform
Solid, static block that **Entities** can collide upon. 

### One-Way Platform
**Entities** can enter platform from all but top side.

### Moving Platform
A platform that has a defined path it follows and can carry **Entities** upon it.

### Ledge
The edge of a platform. Player is able to hang from some platform ledges in game, and some enemy's AI will consider these as they would walls.