# 🕹️ Welcome to SajiloPyGame Wiki

**SajiloPyGame** is a beginner-friendly Python module built on top of the popular `pygame` library. It simplifies game development for students, hobbyists, and beginners, especially in Nepal, by abstracting the complex parts of `pygame` into easier functions and classes.

---

## 🚀 Getting Started

To install **SajiloPyGame**, clone the repository:

```bash
git clone https://github.com/SudipVikram/sajilopygame
```

Make sure you have Python and `pygame` installed:

```bash
pip install pygame
```

Then you can run the examples or create your own game using `sajilopygame.py`.

---

## 📂 Repository Structure

```
sajilopygame/
├── example1.py        # Sample example using SajiloPyGame
├── sajilopygame.py    # Main simplified game library
├── README.md
└── LICENSE
```

---

## 📦 Features

- 🎨 Simplified functions for drawing shapes and handling input  
- 🧠 Easy-to-understand class structure  
- 👨‍🏫 Great for teaching programming to school/college students  
- ⚡ Lightweight and built with minimal dependencies

---

## ✨ Barebone Code

Here’s how easy it is to start using SajiloPyGame:

```python
from sajilopygame import sajilopygame

# initializing
game = sajilopygame()

# adding a title to the window
game.window_title("Space Invaders")

adding an icon to the window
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

    game.refresh_window()

```

---

## 📘 Documentation

You can explore more documentation through:

- ✅ Examples in this repository
- 📄 Function descriptions coming soon to the Wiki!
- 🔍 Source code in `sajilopygame.py` (very readable!)

---

## 👨‍🏫 For Educators

SajiloPyGame is being used in schools to teach students the fundamentals of game design using Python.

If you're an educator and want to integrate this into your teaching, feel free to contribute or reach out!

---

## 🤝 Contributing

We welcome contributions! If you'd like to:

- 🐛 Fix bugs  
- 🚀 Add new features  
- 📚 Improve documentation  

Just fork the repo and submit a pull request.

---

## 📬 Contact

Maintained by **Sudip Vikram**  
For questions, suggestions, or collaborations, please open an issue or contact via GitHub.

---

```