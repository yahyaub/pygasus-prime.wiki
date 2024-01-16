### Setting up the dev environment
* Download Python from https://www.python.org/downloads/
* Setup PyGame following the guide at https://www.pygame.org/wiki/GettingStarted
* Open your terminal and clone this repo with `git clone https://github.com/yahyaub/pygasus-prime.git`
* cd into the pygasus-prime directory and run `./new_game.sh ../racing_game` to make a new directory where you'll edit files for your game.
* cd out of pygasus-prime with `cd ../`
* cd into the racing_game directory and run `python main.py`

If everything is set up, you should see the pygame window pop up with a blank screen.

### Coming up with an idea
For this tutorial, we will work on a simple racing game prototype:
1. A player will be able to accelerate.
2. A player will be able to change gear.
3. A player will race against 3 CPU players.
4. There will be a winner.

### The game needs some art
I use [Paint.NET](https://www.getpaint.net/download.html) for my assets, but any drawing tool will suffice as long as you are able to draw pixel art with it.

Pygasus Prime only supports image assets at the moment. For this game, that means the player car, CPU cars, race track and finish line.
Since fonts are loaded as an image, fontsheets are also supported.

Here are the cars in a spritesheet. Each sprite is 16 x 16 pixels, the default size for each sprite in a spritesheet)
![16 x 16px car spritesheet](https://github.com/yahyaub/pygasus-prime/assets/72282969/e7686b02-cbd1-4054-bbaa-5f1d0c5d5b97)

Here is the race track, a simple 16 x 16px image
![16 x 16px race track](https://github.com/yahyaub/pygasus-prime/assets/72282969/5cf92aee-b4eb-4a92-9bb5-93d05861880c)

Here is the finish line, a simple 24 x 4px image
![image](https://github.com/yahyaub/pygasus-prime/assets/72282969/85def367-db2a-4547-8abe-947667a18bb8)

The assets in this tutorial will be available in the `pygasus-prime/tutorials` folder

### Displays, layers and layer items
### CPU players
### The player
### How the game ends
