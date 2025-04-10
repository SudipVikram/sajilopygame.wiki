# 📘 Functions in sajilopygame and what they do.

This page lists and explains all the core functions available in the `sajilopygame` library.

---
# List of Functions in `sajilopygame`

### `__init__`

**Description:**
Initializes the game window, screen dimensions, movement states, key mappings, trigger states, collision logic, sound settings, and life tracking.

---

### `refresh_window`

**Description:**
Updates the window display, handles event detection for quit and keypresses, manages position updates for entities, triggers, collisions, and checks for game over state.

---

### `window_title`

**Description:**
Sets the title of the game window.

---

### `favicon`

**Description:**
Sets the window icon from an image file.

---

### `background_color`

**Description:**
Fills the window with a solid color background.

---

### `background_image`

**Description:**
Loads and sets an image as the background for the window.

---

### `create_player`

**Description:**
Initializes and places a player sprite on the screen.

---

### `load_player`

**Description:**
Displays the player sprite and updates it based on key press directions if alternate directional images are available.

---

### `create_enemy`

**Description:**
Initializes and places an enemy sprite on the screen.

---

### `load_enemy`

**Description:**
Displays the enemy sprite and updates it based on key press directions if alternate directional images are available.

---

### `create_object`

**Description:**
Initializes and places a generic object sprite on the screen.

---

### `load_object`

**Description:**
Displays the object sprite and updates it based on key press directions if alternate directional images are available.

---

### `assign_lr_keys`

**Description:**
Assigns left/right arrow key movement for player, enemy, or object with specified intensity.

---

### `assign_ud_keys`

**Description:**
Assigns up/down arrow key movement for player, enemy, or object with specified intensity.

---

### `find_position`

**Description:**
Returns the current position (x, y) of the player, enemy, or object.

---

### `update_position`

**Description:**
Manually sets the position (x, y) of the player, enemy, or object.

---

### `find_size`

**Description:**
Returns the dimensions (width, height) of the player, enemy, or object.

---

### `bound_to_window`

**Description:**
Prevents the entity from moving outside the window boundaries.

---

### `move_left_to_right`

**Description:**
Moves the selected entity horizontally to the right.

---

### `move_right_to_left`

**Description:**
Moves the selected entity horizontally to the left.

---

### `move_top_to_bottom`

**Description:**
Moves the selected entity vertically downward.

---

### `move_bottom_to_top`

**Description:**
Moves the selected entity vertically upward.

---

### `detect_edge`

**Description:**
Detects if an entity is at the edge of the window and returns which edge was hit (top, bottom, left, right).

---

### `bounce_left_right`

**Description:**
Makes an entity bounce between left and right edges.

---

### `bounce_up_down`

**Description:**
Makes an entity bounce between top and bottom edges.

---

### `bounce_top_bottom`

**Description:**
Alias of `bounce_up_down`—makes an entity bounce vertically.

---

### `assign_trigger`

**Description:**
Assigns a movement trigger to an entity with direction and speed.

---

### `trigger`

**Description:**
Executes the trigger movement based on the assigned direction and type.

---

### `assign_collision_effect`

**Description:**
Defines the behavior on collision for an entity (`disappear`, `random`, etc.).

---

### `limit_randomness`

**Description:**
Applies random repositioning to an entity within x and y limits upon collision.

---

### `detect_collision`

**Description:**
Checks for a collision between two entities and triggers the assigned collision behavior if they collide.

---

### `move_to_random`

**Description:**
Moves the specified entity to a random position within the window.

---

### `display_score`

**Description:**
Displays the score (collision count) on the screen.

---

### `get_score`

**Description:**
Returns the current collision count.

---

### `load_sound`

**Description:**
Loads and sets up sounds for background, collision, randomness, trigger, and death events.

---

### `update_max_lives`

**Description:**
Sets the maximum number of lives.

---

### `decrease_life`

**Description:**
Reduces the player’s life count by one and plays death sound if enabled.

---

### `increase_life`

**Description:**
Increases the player’s life count by one.

---

### `display_lives`

**Description:**
Displays the current number of lives on the screen.

---

### `game_over`

**Description:**
Triggers the game over screen and pauses the program until the user closes the window.

---
