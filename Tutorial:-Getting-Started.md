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

Here are the cars in a spritesheet. Each sprite is 16 x 16 pixels, which is the default size for each sprite in a spritesheet <br />
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/e7686b02-cbd1-4054-bbaa-5f1d0c5d5b97" width="256">

Here is the race track, a simple 16 x 16px image <br />
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/5cf92aee-b4eb-4a92-9bb5-93d05861880c" width="64">

Here is the finish line, a simple 24 x 4px image <br />
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/85def367-db2a-4547-8abe-947667a18bb8" width="256">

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
from packages.display.grid import Grid
from packages.display.layer import Layer, LayerItem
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
Now that we have a display that we can draw on, we shall setup its layers
1. Add an empty `RaceTrackLayer` class that extends the base class `Layer`
```
# LAYERS
class RaceTrackLayer(Layer):
  def __init__(self):
    super().__init__()

  def setup(self):
    pass
```
2. Add this layer to `RacingDisplay`
```
# DISPLAY
class RacingDisplay(GameDisplay):
  def __init__(self, name):
    super().__init__(name, GREEN)

    self.add_layer(RaceTrackLayer())
```
3. Do the same thing for a `FinishLineLayer` and a `CarLayer`

The contents of `core/display/racing.py` will look like this
```
import pygame
from pygame.locals import *

from packages.display.game import GameDisplay
from packages.display.grid import Grid
from packages.display.layer import Layer, LayerItem
from packages.value.constants import GREEN

# DISPLAY
class RacingDisplay(GameDisplay):
  def __init__(self, name):
    super().__init__(name, GREEN)

    self.add_layer(RaceTrackLayer())
    self.add_layer(FinishLineLayer())
    self.add_layer(CarLayer())

# LAYERS
class RaceTrackLayer(Layer):
  def __init__(self):
    super().__init__()

  def setup(self):
    pass

class FinishLineLayer(Layer):
  def __init__(self):
    super().__init__()

  def setup(self):
    pass

class CarLayer(Layer):
  def __init__(self):
    super().__init__()

  def setup(self):
    pass

# ITEMS
```

As you can see, each Layer is its own independent class.

## The race track
If we were to run this code, nothing will happen. We need to add some items (image sprites) to the layers first. Let's start with setting up the race track.

1. Open `core/image/loader.py` and enter both the race track and finish line images to the `ImageLoader.run()` method like so:
```
def run(self):
    images = {
      "race_track": "race_track.png",
      "finish_line": "finish_line.png"
    }

    Image.load_many(images)
```
2. Go back to `core/display/racing.py` and add a new race track item class that extends `LayerItem` like so
```
# ITEMS
class RaceTrackItem(LayerItem):
  def __init__(self):
    super().__init__("race_track")

  def update(self):
    pass

  def update_event(self, event):
    pass
```
3. Add a similar class for the finish line
```
class FinishLineItem(LayerItem):
  def __init__(self):
    super().__init__("finish_line")

  def update(self):
    pass

  def update_event(self, event):
    pass
```

4. With all the setup done, we can update our FinishLineItem. We will use the "finish_line" image at position (1,1) and redraw it so that it's 8 long and 1 wide.
```
class FinishLineItem(LayerItem):
  def __init__(self):
    position = Grid.tuple_number_to_pixel((1,1))
    dimensions = Grid.tuple_number_to_pixel((8, 1))

    super().__init__("finish_line", position, dimensions)

  def update(self):
    pass

  def update_event(self, event):
    pass
```

5. The item visual has been defined, but we need to add it to the layer for it to actually be visible. So we add it to the FinishLineLyaer. It's quite simple
```
class FinishLineLayer(Layer):
  def __init__(self):
    super().__init__()

  def setup(self):
    finish_line = FinishLineItem()

    self.add_item(finish_line)
```
6. Run `python main.py` and you should see a screen like
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/153afaf1-90ea-4684-b29b-47a155068e70" width="256">

7. Now, we need to add the race track. We essentially want to take our single tile, and tile it.
To achieve this, we need to first make sure that a race track item is defined with a position
```
class RaceTrackItem(LayerItem):
  def __init__(self, x, y):
    print(x,y)
    super().__init__("race_track", (x, y))

  def update(self):
    pass

  def update_event(self, event):
    pass
```
8. Next, we have to define a nested while loop in the race track layer that will cover a rectangular area that is as wide as our finish line

```
class RaceTrackLayer(Layer):
  def __init__(self):
    super().__init__()

  def setup(self):
    x = 1
    y = 0

    while x <= 8:
      while y <= 7:
        x_px = Grid.number_to_pixel(x)
        y_px = Grid.number_to_pixel(y)

        self.add_item(RaceTrackItem(x_px, y_px))
        y += 1
      x += 1
      y = 0
```

9. Run `python main.py` and you should see the race track! WELL DONE!
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/9c40642d-94fe-41a5-b1d7-790f925e9869" width="256">

# CPU players
# The player
# How the game ends
