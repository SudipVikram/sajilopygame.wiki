# Welcome to the sajilopygame wiki!

## The Barebones
`import sajilopygame from sajilopygame

# Instantiating the object; here you can supply wwidth(window width) and wheight(window height) as values
# by default it is set to wwidth = 800, wheight = 600
game = sajilopygame()

# title of the window
game.window_title("Space Invaders")

# icon of the window
game.favicon("ufo.png")

# creating an object bullet
game.create_object(image_path="bullet.png", org=(370 + 16, 480 + 10))

# creating a player
game.create_player(image_path="spaceship.png", org=(370, 480))

# creating an enemy
game.create_enemy(image_path="alien.png", org=(370, 40))

while True:
    game.background_color((255, 255, 255))
    game.background_image('background.png')
    game.load_object()
    game.load_player()
    game.load_enemy()

    game.refresh_window()`
