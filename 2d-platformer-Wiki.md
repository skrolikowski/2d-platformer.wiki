## TOC
- [Entities](#entities)
- [Components](#components)
- [Behaviors](#behaviors)
- [Environment](#environment)

## Entities

## Components

## Behaviors
Each behavior has two required methods:
- `pass()` - passing conditions required to execute behavior
- `execute()` - behavior commands

While **Components** apply attributes to **Entities**, **Behaviors** will act on those attributes given certain criteria. These criteria can be:
- Does the **Entity** have the attributes? (e.g. **Components**)
- Have the condition been met to execute the behavior? (e.g. `pass() == true`)

### Patrol

| `pass()` | `excute()` | |
|:- |:- | - |
| Always. | Walk for an amount of time, pause for an amount of time, then repeat.. (reverse direction upon **wall** or **ledge**). | ![](https://github.com/skrolikowski/2d-platformer/blob/master/res/wiki/patrol.gif?raw=true) |

### Attack

| `pass()` | `excute()` | |
|:- |:- | - |
| Has a target | Attack identified target until *conditions are met. (*conditions undetermined as of yet) | ![](https://github.com/skrolikowski/2d-platformer/blob/master/res/wiki/attack.gif?raw=true) |

### Slingshot
| `pass()` | `excute()` | |
|:- |:- | - |
| Has a target | Fling oneself in at an arc and direction, and then returning to it's original position.| |

## Environment

### Platform
Solid, static block that **Entities** can collide upon. 

### One-Way Platform
**Entities** can enter platform from all but top side.

### Moving Platform
A platform that has a defined path it follows and can carry **Entities** upon it.

### Ledge
The edge of a platform. Player is able to hang from some platform ledges in game, and some enemy's AI will consider these as they would walls.

