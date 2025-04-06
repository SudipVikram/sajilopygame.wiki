# 📘 Function Descriptions

This page lists and explains all the core functions available in the `sajilopygame` library.

---

## 🎮 Initialization & Setup

### `__init__(wwidth=800, wheight=600)`
Initializes the game window, sets dimensions, and prepares key states and trigger systems.

### `window_title(title)`
Sets the title of the game window.

### `favicon(image_path)`
Sets the window icon using the image provided at `image_path`.

### `background_color(color)`
Fills the game window with a solid background color (RGB tuple).

### `background_image(image_path)`
Sets an image as the background.

---

## 🧍 Player, Enemy & Object Management

### `create_player(image_path, org=(370,480))`
Loads a player image and sets its initial position.

### `load_player()`
Draws the player image on the screen.

### `create_enemy(image_path, org=(370,40))`
Loads an enemy image and sets its initial position.

### `load_enemy()`
Draws the enemy image on the screen.

### `create_object(image_path, org=(370,240))`
Loads an object image and sets its initial position.

### `load_object()`
Draws the object image on the screen.

---

## 🎮 Movement Control

### `assign_lr_keys(type="player", intensity=(1,1))`
Assigns left/right key movement for a `player`, `enemy`, or `object`.  
`intensity` defines how fast they move.

### `assign_ud_keys(type="player", intensity=(1,1))`
Assigns up/down key movement.  
Same `type` and `intensity` parameters as `assign_lr_keys`.

---

## 🧭 Position and Size Utilities

### `find_player_position()`
Returns the `(x, y)` coordinates of the player.

### `find_enemy_position()`
Returns the `(x, y)` coordinates of the enemy.

### `find_object_position()`
Returns the `(x, y)` coordinates of the object.

### `update_player_position(x, y)`
Manually sets the player's position.

### `update_enemy_position(x, y)`
Manually sets the enemy's position.

### `update_object_position(x, y)`
Manually sets the object's position.

### `find_player_size()`
Returns the `(width, height)` of the player sprite.

### `find_enemy_size()`
Returns the `(width, height)` of the enemy sprite.

### `find_object_size()`
Returns the `(width, height)` of the object sprite.

---

## ⛔ Boundary Constraints

### `bound_player_to_window()`
Ensures the player cannot move outside the screen window.

### `bound_enemy_to_window()`
Ensures the enemy cannot move outside the screen window.

---

## 🔁 Game Loop Utilities

### `refresh_window()`
Handles screen update, key events, and input-based movement.  
Also handles trigger events and quitting the game (like pressing `Esc` or clicking the close button).

---
