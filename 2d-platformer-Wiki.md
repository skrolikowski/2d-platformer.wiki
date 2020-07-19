## TOC
- [Entities](#entities)
- [Components](#components)
- [Behaviors](#behaviors)
- [Environment](#environment)

## Entities

## Components
Components make up an **Entity**'s attributes. Each component will add additional attributes and helper functions to manage those attributes. Zero to many components can be added per **Entity**.


> Using [Modern](https://github.com/skrolikowski/modern) for a pseudo-OOP and [Mixin](https://en.wikipedia.org/wiki/Mixin) support. Sort of like [Entity Component Systems](https://en.wikipedia.org/wiki/Entity_component_system).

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
| **Patrol**    | Walk for `t`, pause for `t`.                                 | --                   | Axis              | ![](https://github.com/skrolikowski/2d-platformer/blob/master/res/wiki/patrol.gif?raw=true) |
| **Sinwave**   | Move in sine wave fashion.                                   | --                   | Axis              |                                                              |
| **Bounce**    | Reverse direction.                                           | `ledge/wall` contact | Axis              |                                                              |
| **Slingshot** | Project in `angle` + `range` for `t`, then return to original `pos`. | detects `target`     | Axis, Detection   |                                                              |
| **Alert**     | Alerts nearby allies to presense of `target`.                | detects `target`     | Detection         |                                                              |
| **Revive**    | Revive oneself after `t`.                                    | is dead              | Life              |                                                              |
| **Regen**     | Regain HP at `hp/dt `for `t`.                                | `hp < maxHP`         | Life              |                                                              |
| **Attack**    | Attack identified `target`                                   | detects `target`     | Attack, Detection | ![](https://github.com/skrolikowski/2d-platformer/blob/master/res/wiki/attack.gif?raw=true) |


## Environment

### Platform
Solid, static block that **Entities** can collide upon. 

### One-Way Platform
**Entities** can enter platform from all but top side.

### Moving Platform
A platform that has a defined path it follows and can carry **Entities** upon it.

### Ledge
The edge of a platform. Player is able to hang from some platform ledges in game, and some enemy's AI will consider these as they would walls.

