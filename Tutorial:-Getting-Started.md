# Setting up the dev environment
* Download Python from https://www.python.org/downloads/
* Setup PyGame following the guide at https://www.pygame.org/wiki/GettingStarted
* Open your terminal and clone this repo with `git clone https://github.com/yahyaub/pygasus-prime.git`
* cd into the pygasus-prime directory and run `./new_game.sh ../racing_game` to make a new directory where you'll edit files for your game.
* cd out of pygasus-prime with `cd ../`
* cd into the racing_game directory and run `python main.py`

If everything is set up, you should see the pygame window pop up with a blank screen.

Other setup includes:
* Opening an art editor of your choice. Any editor is fine as long as it can make pixel art. I use [Paint.NET](https://www.getpaint.net/download.html) for my image assets
* Opening the racing_game folder with your favourite text editor. I have been using [Kate](https://kate-editor.org/get-it/) ever since Atom was discontinued.

# Coming up with an idea
For this tutorial, we will work on a simple racing game prototype:
1. A player will be able to accelerate.
2. A player will be able to change gear.
3. A player will race against 3 CPU players.
4. There will be a winner.

# The game needs some art
Pygasus Prime only supports image assets at the moment. For this game, that means the player car, CPU cars, race track and finish line.
Since fonts are loaded as an image, fontsheets are also supported.

Here are the cars in a spritesheet. Each sprite is 16 x 16 pixels, the default size for each sprite in a spritesheet)
![car_spritesheet](https://github.com/yahyaub/pygasus-prime/assets/72282969/e7686b02-cbd1-4054-bbaa-5f1d0c5d5b97)

Here is the race track, a simple 16 x 16px image
![race_track](https://github.com/yahyaub/pygasus-prime/assets/72282969/5cf92aee-b4eb-4a92-9bb5-93d05861880c)

Here is the finish line, a simple 24 x 4px image
![finish_line](https://github.com/yahyaub/pygasus-prime/assets/72282969/85def367-db2a-4547-8abe-947667a18bb8)

The assets in this tutorial will be available in the `pygasus-prime/tutorials` folder

# Displays, layers and layer items

## The game display
Here we will define the display where our racing game prototype will be drawn and played on.

1. Go ahead and make a new file called `racing.py` in the `core/display/` directory
2. Copy everything in the `blank.py` and paste it in `racing.py`
3. Change the name of the class to `Racing` and change the `BLACK` import to `GREEN`. Your new file should look like this:
```import pygame
from pygame.locals import *

from packages.display.game import GameDisplay
from packages.value.constants import GREEN

# DISPLAY
class RacingDisplay(GameDisplay):
  def __init__(self, name):
    super().__init__(name, GREEN)

# LAYERS

# ITEMS
```

4. Open `core/game/starter.py` and replace the BlankDisplay import with your new RacingDisplay class like so `from core.display.racing import RacingDisplay` . The file should now look like this:
```import pygame
from pygame.locals import *

from core.display.racing import RacingDisplay

from core.font.font import MyFont
from core.image.loader import ImageLoader, SpritesheetLoader
from packages.display.main import MainDisplay

class GameStarter:
  def __init__(self):
    pass

  def run(self):
    ImageLoader().run()
    SpritesheetLoader().run()
    MyFont().load()
    self._setup_displays()

  def _setup_displays(self):
    MainDisplay().setup()
    RacingDisplay("racing_display").setup()
```
5. Run `python main.py` in your terminal and voila! The screen is now green. Congratulations on your first display 🥳 

## Layers and layers

# CPU players
# The player
# How the game ends
