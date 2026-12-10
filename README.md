# Dragon Snake

A snake game where the snake is a dragon. Eat flames to grow, unlock fire breath after 10 flames, and burn rocks for bonus points.

**▶ [Play it in your browser](https://buyung-baniql.github.io/snake/)**

![Dragon Snake gameplay: the dragon breathing a fireball near rocks and a flame](docs/screenshot.jpg)

## Play

Play online at **https://buyung-baniql.github.io/snake/**, or open `index.html` in any modern browser. It's a single file with no build step and no dependencies.

## Controls

| Action | Keys |
| --- | --- |
| Move | Arrow keys or WASD (swipe on touch screens) |
| Breathe fire | F or Shift (tap the board, or the **Breathe fire** button) |
| Start / pause / resume | Space or Enter |

## Rules

- Each flame you eat is worth 1 point. The dragon grows and speeds up a little each time.
- After 10 flames the dragon learns to breathe fire. Fireballs fly two squares per move.
- A rock appears after every 3 flames, up to 12 at a time. Burning one gives +2 points.
- Hitting a wall, a rock or your own body ends the game. A new game starts by itself after 3 seconds.
- Your best score is saved in the browser.

## Tuning

Gameplay settings are constants at the top of the script in `index.html`: `FIRE_TO_UNLOCK`, `ROCK_EVERY`, `ROCK_POINTS`, `SHOT_COOLDOWN`, `START_SPEED`, `MAX_SPEED`, `RESTART_DELAY`, `WAVE_AMP` and `WAVE_LEN`.
