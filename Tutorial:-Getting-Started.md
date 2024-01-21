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
2. A player will race against 3 CPU players.
3. There will be one winner.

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
from packages.display.layer import Layer, LayerItem, TextItem
from packages.value.constants import GREEN
from packages.value.random import Random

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
Run `python main.py` in your terminal and voila! The screen is now green. Congratulations on your first display 🥳 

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
from packages.display.layer import Layer, LayerItem, TextItem
from packages.value.constants import GREEN
from packages.value.random import Random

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
Run `python main.py` and you should see a screen like  
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/153afaf1-90ea-4684-b29b-47a155068e70" width="256">

6. Now, we need to add the race track. We essentially want to take our single tile, and tile it.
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
7. Next, we have to define a nested while loop in the race track layer that will cover a rectangular area that is as wide as our finish line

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

Run `python main.py` and you should see the race track! WELL DONE!  
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/9c40642d-94fe-41a5-b1d7-790f925e9869" width="256">

# CPU players
Okay! So we have an empty race track, great. The cars can start rolling in.

We will have to manage this a bit differently to the race track, because the car images are in a **spritesheet**

<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/e7686b02-cbd1-4054-bbaa-5f1d0c5d5b97" width="256">

1. First, we need to match names to each image that will be 'cut out'. Open up `core/value/constants.py` and place in the image keys
```
## SPRITESHEET KEYS
RACE_CAR_KEYS = [
  ["p1", "p2"],
  ["p3", "p4"]
]
```
Take note: the image keys for each row in our spritesheet is defined in an array ie `["p1", "p2"]` will refer to the blue and red car respectively, likewise `["p3", "p4"]` will refer to the bottom two cars.

2. Now that we know where the images are and what we will call them, let's return to `core/image/loader.py`. This time, we will modify the `SpritesheetLoader` class. This class will 'cut out' the images and store them separately. Don't forget to import the constant we just defined!
```
import pygame
from pygame.locals import *

from core.value.constants import RACE_CAR_KEYS

from packages.image.image import Image
from packages.image.spritesheet import ImageSpritesheet

class ImageLoader():
  def run(self):
    images = {
      "race_track": "race_track.png",
      "finish_line": "finish_line.png"
    }

    Image.load_many(images)

class SpritesheetLoader():
  def run(self):
    spritesheets = {
      "race_cars": ["race_cars.png", RACE_CAR_KEYS]
    }

    ImageSpritesheet().load_many(spritesheets)
```
3. Nice and easy right?

In `core/display/racing.py`, we will define a generic Car base class that will be shared by both the player and cpu players
```
class Car(LayerItem):
  def __init__(self, image_key, x):
    y = Grid.number_to_pixel(5.6)
    position = (x, y)

    width = Grid.number_to_pixel(1)
    height = Grid.number_to_pixel(1.5)
    dimensions = (width, height)

    super().__init__(image_key, position, dimensions)

  def update(self):
    pass

  def update_event(self, event):
    pass
```
This handles the initial position of the cars as well as their set dimensions (in pixels)

4. Now all we need is to add a CPU car class that will randomly select one of the cpu players ie p2, p3 or p4. Place this class under the Car base class, otherwise Python will throw an error
```
class Car(LayerItem):
  # ...

class CpuCar(Car):
  def __init__(self, x):
    image_key = Random.list_item(["p2", "p3", "p4"])
    x_px = Grid.number_to_pixel(x)

    super().__init__(image_key, x_px)
```

5. Finally (well almost), we add the cpu cars to the car layer like so
```
class CarLayer(Layer):
  def __init__(self):
    super().__init__()

  def setup(self):
    cpu1 = CpuCar(1.5)
    cpu2 = CpuCar(5.5)
    cpu3 = CpuCar(7.5)

    self.add_item(cpu1)
    self.add_item(cpu2)
    self.add_item(cpu3)
```

Run `python main.py` and there they are, the cpu cars! We've left a space for the player car, but there's still one more thing we need to do before adding that in
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/bb70a776-f2fc-4322-8f14-78ffe1e35dce" width="256">

6. The cpus need to move otherwise this racing game will be too easy. They need some speed and for added variance, a constant acceleration. Simple and crude sure, but it will get the job done 😄 

Let's get them moving by adding a `speed` and `acceleration` attribute. We will also add an `is_driving` flag to help with the state of the car
```
class CpuCar(Car):
  def __init__(self, x):
    image_key = Random.list_item(["p2", "p3", "p4"])
    x_px = Grid.number_to_pixel(x)
    super().__init__(image_key, x_px)

    self.speed = Random.list_item([0.05, 0.10, 0.15, 0.20])
    self.acceleration = Random.list_item([0.001, 0.002, 0.004, 0.008, 0.016])
    self.is_driving = True

  def update(self):
    if not self.is_driving:
      return

    if self.position[1] < 0 and self.is_driving:
      self.is driving = False
      return

    x = self.position[0]
    y = self.position[1] - ((self.speed + self.acceleration) * self.dt)
    self.position = (x, y)
```

Run `python main.py` and you should see the 3 cars moving straight up the track and stopping once they hit the edge of the window  
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/87728713-2df3-4116-8182-06abe1cd0b25" width="256">

# The player
Beautiful, now all is ready for the player to compete in this race. The player will need to be stationary in the beginning and slowly build up speed at the press of the `W Key`. As an added fun thing, the acceleration will be lost once the `W Key` has been released and will have to be built up again.

1. To do that, let's quickly add a `PlayerCar` class somewhere below the `Car` class
```
class Car(LayerItem):
  # ...

class PlayerCar(Car):
  def __init__(self, x):
    x_px = Grid.number_to_pixel(x)
    super().__init__("p1", x_px)

    self._reset()

  def update(self):
    if not self.is_driving:
      return

    if self.position[1] < 0 and self.is_driving:
      self.is_driving = False

      self.layer.finished[self.name] = self.layer.placements[self.layer.placement_i]
      self.layer.placement_i += 1
      return

    if self.is_driving:
      x = self.position[0]
      y = self.position[1] - ((self.speed + self.acceleration) * self.dt)
      self.position = (x, y)

      self.acceleration += 0.002

  def update_event(self, event):
    if event.type == KEYDOWN:
      if event.key == K_w:
        self.is_driving = True
    if event.type == KEYUP:
      if event.key == K_w:
        self._reset()

  def _reset(self):
    self.speed = 0.07
    self.acceleration = 0.002
    self.is_driving = False
```

2. And don't forget to add the player car to `CarLayer`
```
class CarLayer(Layer):
  def __init__(self):
    super().__init__()

  def setup(self):
    cpu1 = CpuCar(1.5)
    cpu2 = CpuCar(5.5)
    cpu3 = CpuCar(7.5)
    player = PlayerCar(3.5)

    self.add_item(cpu1)
    self.add_item(cpu2)
    self.add_item(cpu3)
    self.add_item(player)
```

Run `python main.py` and you'll see the other cars moving without you! Quickly, press and hold down the `W Key` and catch up to them  
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/d7d33f81-b4a5-46c2-bcdf-c84cdeba511e" width="256">

# How the game ends
The game will end once the player has crossed the finished line and cannot move forward anymore. Depending on the player's place, the game will either write "You WIN!" or "Try again."

1. All cars need to track what place they come in, and we can handle this in our `Car` base class
```
class CarLayer(Layer):
  def __init__(self):
    super().__init__()

    self.placement_i = 0
    self.placements = ["1st", "2nd", "3rd", "4th"]
    self.finished = {}

  # ...

  def update_self(self):
    if self.placement_i > 3:
      self.placement_i = 0
```
2. Now, all the `CpuCar` and `PlayerCar` need to do is let the `CarLayer` know when they've crossed the line
```
class PlayerCar(Car):
  # ...

  def update(self):
    if not self.is_driving:
      return

    if self.position[1] < 0 and self.is_driving:
      self.is_driving = False

      self.layer.finished[self.name] = self.layer.placements[self.layer.placement_i]
      self.layer.placement_i += 1
      return

    if self.is_driving:
      x = self.position[0]
      y = self.position[1] - ((self.speed + self.acceleration) * self.dt)
      self.position = (x, y)

      self.acceleration += 0.002

  # ...

class CpuCar(Car):
  # ...

  def update(self):
    if not self.is_driving:
      return

    if self.position[1] < 0 and self.is_driving:
      self.is_driving = False

      self.layer.finished[self.name] = self.layer.placements[self.layer.placement_i]
      self.layer.placement_i += 1
      return

    x = self.position[0]
    y = self.position[1] - ((self.speed + self.acceleration) * self.dt)
    self.position = (x, y)
```

Voila! The car placements are being tracked, but we can't see it on screen. For the last part, we need to go ahead and add some final game messages

3. We will quickly draw up a fontsheet with each character being 7x7px in dimension  
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/0038b347-7f0f-4f47-830f-a134939e38b6" width="256">

4. To include the font, we add the characters to `core/values/constants.py`
```
RACE_FONT_DIM = (7, 7)
RACE_FONT_KEYS = [
  "1234!.",
  "youwin",
  "traghs",
  "d "
]
```

5. Next, we import these constants in `core/font/font.py`, add a custom fontsheet for our characters and then link it with the image we made
```
import pygame
from pygame.locals import *

from core.value.constants import RACE_FONT_DIM, RACE_FONT_KEYS

from packages.font.font import Font, FontDatum
from packages.image.spritesheet import Fontsheet

class MyFont(Font):
  def __init__(self):
    font_data = {
      "race_font": FontDatum("race_font", "race_font.png", RACE_FONT_KEYS, RACE_FONT_DIM, RaceFontsheet)
    }

    super().__init__(font_data)

class RaceFontsheet(Fontsheet):
  def __init__(self):
    super().__init__(28)
```

6. Moving back to `core/display/racing.py`, we add a `GameMessage` that will extend the `TextItem` class
```
# ITEMS
class GameMessage(TextItem):
  def __init__(self, message):
    x = 0
    y = 0
    super().__init__(message, (x, y))

  def update(self):
    pass

  def update_event(self, event):
    pass
```

7. Perfect! The final step is to now place our message on the screen once all cars have crossed the line and we are done!
```
class CarLayer(Layer):
  def __init__(self):
    super().__init__()

    self.placement_i = 0
    self.placements = ["1st", "2nd", "3rd", "4th"]
    self.finished = {}

  def setup(self):
    cpu1 = CpuCar(1.5)
    cpu2 = CpuCar(5.5)
    cpu3 = CpuCar(7.5)
    self.player = PlayerCar(3.5)

    self.add_item(cpu1)
    self.add_item(cpu2)
    self.add_item(cpu3)
    self.add_item(self.player)

  def update_self(self):
    if self.placement_i > 3:
      self.placement_i = 0

      self.add_text_item(GameMessage(self.finished[self.player.name], 3, 4))
      if self.finished[self.player.name] == "1st":
        self.add_text_item(GameMessage("you win!", 3, 5))
      else:
        self.add_text_item(GameMessage("try again...", 3, 5))
```

Run `python main.py` and hey ho bingo bongo, once all cars crossed the finish line, the final message is show. You can close the window and play again.  
<img src="https://github.com/yahyaub/pygasus-prime/assets/72282969/7ea61d6f-7a98-4d9b-a383-0c6c3f08adab" width="256">

## GAME OVER (Summary)

The video game prototype is now finished and can be played over and over by yourself and testers for you to build upon your ideas. There is now a base from which you can begin your iterations and make something super fun!

Congratulations on a job well done! You did great 😄 

Have fun designing and implementing your game ideas!!