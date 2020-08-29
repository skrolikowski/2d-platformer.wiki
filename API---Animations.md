## Sheet

Spritesheet module used to split into quads and used for animations or individual sprites.

```lua
-- create spritesheet
local sheet = Sheet()
    	:load('res/sheets/hero_sword.png')
    	:split(50, 48)
```

### API

| Name                   | Does...                                                      |
| ---------------------- | ------------------------------------------------------------ |
| `new()`                | Creates new **Sheet** instance.                              |
| `load(path)`           | Loads spritesheet as an [Image](https://love2d.org/wiki/Image). |
| `split(width, height)` | Splits Image into equal dimension [Quad](https://love2d.org/wiki/Quad)s, by `width` & `height`. |
| `query(row, col)`      | Queries quad in `row`/`col`.                                 |

## Animator

Animation manager. Holds all animations ready for triggering each individual animation or multiple.

```lua
-- create animated sprite
local sprite = Animator({
    	walk = Animation(sheet)
    		:frames({1,1,1,4})
    		:at(8)
  })
```

### API

| Name                   | Does...                                              |
| ---------------------- | ---------------------------------------------------- |
| `new(animations)`      | Creates new **Animator** instance with `animations`. |
| `add(name, animation)` | Adds new `animation` with `name`.                    |
| `remove(name)`         | Removes animation with `name`.                       |
| `get(name)`            | Get animation by `name`.                             |
| `has(name)`            | Has animation with `name`.                           |

## Animation

Single animation, allowing API interface to control animation.

```lua
-- play animation
sprite:get('walk'):play()
```

### API

| Name           | Does...                                          |
| -------------- | ------------------------------------------------ |
| `new(sheet)`   | Creates new **Animation** instance with `sheet`. |
| `frames(...)`  | Add frames to animation.                         |
| `at(fps)`      | Frames per second.                               |
| `reverse()`    | Reverses direction of animation.                 |
| `after(cb)`    | Fire callback after animation.                   |
| `once()`       | Animation will run one time.                     |
| `twice()`      | Animation will run two times.                    |
| `times(total)` | Animation will run `total` amount of times.      |
| `loop()`       | Animation will run infinite amount of times.     |

### Controls

| Name                   | Does...             |
| ---------------------- | ------------------- |
| `play()/run()/start()` | Starts animation.   |
| `stop()`               | Stops animation.    |
| `enable()`             | Enables animation.  |
| `disable()`            | Disables animation. |


