## TOC

- [Entities](#entities)
- [Components](#components)
- [Systems](#systems)


## World

The **World** a collection of **Entities** (`items`) that act within it, offering helper methods to manage those entities. A [Grid](https://github.com/skrolikowski/2d-platformer/blob/master/src/world/grid/grid.lua) is used for broad-phase collision detection.

#### Methods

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

#### Contact Events

| Name                      | Does...                                                      |
| ------------------------- | ------------------------------------------------------------ |
| `onResolve(con, nextPos)` | Collider has opportunity to resolve collision before entity notification. |
| `onContact(con)`          | Both participants will be notified after collision resolution (if specified). |

## Entities


## Components

Components make up an **Entity**'s attributes. Each component will add additional attributes and helper functions to manage those attributes. Zero to many components can be added per **Entity**.


> Using [Modern](https://github.com/skrolikowski/modern) for a pseudo-OOP and [Mixin](https://en.wikipedia.org/wiki/Mixin) support. Sort of like [Entity Component Systems](https://en.wikipedia.org/wiki/Entity_component_system).

| Name          | Does...                                                    | Attributes...                 |
| ------------- | ---------------------------------------------------------- | ----------------------------- |
| **Aim**       | Holds `isAiming` flag.                                     | `isAiming`                    |
| **Animation** | Holds information for the entity's animation.              | `sprite`                      |
| **Attack**    | Holds `isAttacking` flag, and attack cooldown.             | `isAttacking`,`tAtkCooldown`  |
| **Axis**      | Directional focus (i.e. movement, aiming).                 | `axis`, `facing`              |
| **Crouch**    | Holds crouching flag.                                      | `isCrouching`                 |
| **Damage**    | Holds damage attribute information.                        | `_dmg`                        |
| **Dash**      | Holds `isDashing` flag.                                    | `isDashing`                   |
| **Dead**      | Holds `isDead` flag, and how long since death.             | `isDead`, `tDead`             |
| **Defense**   | Holds `def` attribute.                                     | `_def`                        |
| **Guard**     | Holds `isGuarding` flag.                                   | `isGuarding`                  |
| **Health**    | Holds health attribute information.                        | `_hp`,`_hpMax`                |
| **Hit**       | Holds `isTakingHit` flag, and hit cooldown.                | `isTakingHit`, `tHitCooldown` |
| **Jump**      | Holds jumping flags and other information.                 | `isJumping`,`isDJumping`      |
| **Lock**      | Holds `isLocked` flag, for locking position (i.e. aiming). | `isLocked`                    |
| **Mana**      | Holds mana attribute information.                          | `_mp`,`_mpMax`                |
| **Proximity** | Holds ground and wall flags.                               | `isOnWall`,`isOnGround`       |
| **Revive**    | Holds `isReviving` flag.                                   | `isReviving`                  |
| **Roll**      | Holds `isRolling` flag, and other information.             | `isRolling`                   |
| **Source**    | Holds pointer to source entity,                            | `_src`                        |
| **Stamina**   | Holds stamina attribute information.                       | `_sp`,`_spMax`                |
| **Stun**      | Holds `isStunned` flag and delay.                          | `isStunned`                   |
| **Target**    | Holds targets and target count.                            | `_targets`,`_targetCount`     |
| **Transform** | Holds entity position and dimensions.                      | `_pos`, `_width`, `_height`   |
| **Velocity**  | Allows for updating entity position.                       | `speed`,  `vel`               |

> Flags will normally be prefixed with `is` (i.e.` isAiming`), just as variables having to do with time are prefixed with `t` (i.e.` tHitCooldown`,`tDead`)

## Systems

| Name          | Does...                                                    | Component(s)                        |
| ------------- | ---------------------------------------------------------- | ----------------------------------- |
| **Aim**       | Locks position; allows for multi-directional axis control. | **Aim**, **Axis**, **Lock**         |
| **Animation** | Complements Animation component.                           | **Axis**, **Animation**             |
| **Attack**    | Launches attack if conditions are met                      | **Attack**, **Axis**                |
| **Crouch**    | Adjusts height for crouching if conditions are met.        | **Crouch**, **Transform**           |
| **Dash**      | Adjusts speed attribute for dashing.                       | **Dash**, **Velocity**              |
| **Death**     | Handles death condition based on the health attribute.     | **Dead**, **Health**                |
| **Decay**     | Decreases entity's health over time.                       | **Health**                          |
| **Debug**     | Draws entity bounds and current state.                     | **Transform**                       |
| **Defense**   | Displays defense attribute.                                | **Defense**, **Transform**          |
| **Detection** | Queries targets within range and sight.                    | **Axis**, **Transform**, **Target** |
| **Expire**    | Removes entity from world after specified delay.           |                                     |
| **Follow**    | Follows source entity (i.e. a hero's attack).              | **Source**                          |
| **Guard**     | Adjusts defense attribute for guarding against attacks.    | **Defense**, **Guard**              |
| **Gravity**   | Applies gravity force to entity.                           | **Velocity**                        |
| **Health**    | Displays health attribute.                                 | **Health**, **Transform**           |
| **Hit**       | Reacts to attack damage, and adjusts health.               | **Health**, **Hit**                 |
| **Jump**      | Handles jump requests if conditions are met.               | **Jump**, **Velocity**              |
| **Mana**      | Displays mana attribute.                                   | **Mana**, **Transform**             |
| **Move**      | Updates entity `pos` based on `vel` and other forces.      | **Axis**, **Velocity**              |
| **Revive**    | Will revive entity after delay.                            | **Dead**, **Health**, **Revive**    |
| **Roll**      | Handles roll request if conditions are met.                | **Axis**, **Roll**                  |
| **Regen**     | Heals entity over time.                                    | **Health**                          |
| **Stamina**   | Displays stamina attribute.                                | **Stamina**, **Transform**          |
| **Teleport**  | Updates entity's position.                                 | **Transform**                       |

