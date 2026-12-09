# Game Autopsy: Dodge the Blocks

In this unit we started learning about software. For this activity, I asked an AI tool to make a simple video game for me, got it running, and then did an "autopsy" on the code: figuring out what each part does and whether I could predict and control it.

I don't know how to code yet, so **AI wrote all of the code for this game**. My job was to run it, read through it, and figure out how it works.

My game is called **Dodge the Blocks**, made in **Python with Pygame**. You control a blue square at the bottom of the screen and move it left and right with the arrow keys to dodge red blocks falling from the top. Every block you dodge is a point, and the blocks get faster as your score goes up.

![Dodge the Blocks game](/images/dodge-game.png)
*A screenshot of my game. The blue square is me, and the red squares are the falling blocks.*

You can see the full code here: [dodge_game.py](dodge_game.py)

## The Autopsy

### 1. The Canvas (the game window)

Since this is Python and not a web page, there's no HTML canvas. Instead, Pygame makes a window:

```python
WIDTH, HEIGHT = 500, 600
screen = pygame.display.set_mode((WIDTH, HEIGHT))
```

The window is **500 pixels wide and 600 pixels tall**. If I made the width bigger, the window would be wider and I'd have more room to dodge. Blocks would also be more spread out, since they spawn anywhere across the width.

### 2. The State Variables

These are the things the game keeps track of while you play:

```python
player, blocks, score, speed = reset()
game_over = False
```

- `player` is the position of my blue square
- `blocks` is a list of all the red blocks on the screen
- `score` is how many blocks I've dodged
- `speed` is how fast the blocks fall (starts at 4)
- `game_over` is True or False, depending on whether I've lost

They get their starting values from the `reset()` function, which also runs again when you press SPACE to replay.

### 3. The Game Loop

This is the part that runs over and over:

```python
while running:
    clock.tick(60)
```

The `while running:` loop repeats until you close the window, and `clock.tick(60)` makes it run about **60 times per second**. Each time through, it:

1. Checks if you pressed any keys
2. Moves the player
3. Sometimes adds a new block
4. Moves all the blocks down
5. Checks if a block hit the player
6. Redraws everything on the screen

Because this happens so fast, it looks like smooth movement.

### 4. Input Handling

The **left and right arrow keys** move the player:

```python
keys = pygame.key.get_pressed()
if keys[pygame.K_LEFT] and player.left > 0:
    player.x -= 7
if keys[pygame.K_RIGHT] and player.right < WIDTH:
    player.x += 7
```

When you hold an arrow key, it changes the player's **x position** (left/right) by 7 pixels each time the loop runs. The `player.left > 0` and `player.right < WIDTH` parts stop you from going off the edge of the screen.

The **SPACE** key restarts the game, but only if `game_over` is True.

### 5. Collision / Win-Lose Logic

This is how the game knows you got hit:

```python
if block.colliderect(player):
    game_over = True
```

`colliderect` checks if two rectangles are overlapping. If any block overlaps the player, `game_over` becomes True, the game stops, and "GAME OVER" shows up.

### 6. Scoring

The score goes up when a block falls past the bottom of the screen without hitting you:

```python
if block.top > HEIGHT:
    blocks.remove(block)
    score += 1
    if score % 10 == 0:
        speed += 1
```

`score += 1` is the line that adds a point. Every 10 points (`score % 10 == 0`), the speed goes up by 1, which is what makes the game harder over time.

## My Experiment: Making a Change

**What I changed:** the player's movement speed, from 7 to 15:

```python
player.x -= 15
...
player.x += 15
```

**What I predicted:** my square would move about twice as fast, making it easier to dodge.

**What happened:** [WRITE WHAT HAPPENED WHEN YOU TRIED IT, e.g. "It moved way faster, which made dodging easier at first, but it was harder to control and I kept overshooting."]

## What I Learned

Before this, games felt like magic to me. Breaking this one down showed me that a game is just a few simple pieces: some variables that store information, a loop that repeats really fast, checks for key presses, and rules for when things touch. Changing one number was enough to change how the game felt to play.
