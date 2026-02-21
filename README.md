# 🐍 Snake King – 2D Snake Game in C++

A classic console-based Snake Game built using C++.  
This project demonstrates game logic implementation, real-time keyboard handling, and dynamic tail growth in a 2D grid environment.

---

## 🎮 Game Preview

Snake moves inside a 20x20 grid with screen wrapping and score tracking.

---

## 🚀 Features

### 🕹️ Real-Time Movement
- Uses `_kbhit()` and `getch()` from `conio.h`
- Smooth gameplay with `Sleep(30)` delay
- Continuous game loop until game over

### 🎯 Controls
| Key | Action |
|-----|--------|
| W   | Move Up |
| S   | Move Down |
| A   | Move Left |
| D   | Move Right |

---

### 🍎 Fruit System
- Fruit appears at random positions
- Eating fruit:
  - Increases score by **10 points**
  - Increases snake length
  - Generates new fruit at random location

---

### 🐍 Snake Mechanics
- Snake head represented by: `O`
- Snake tail represented by: `o`
- Dynamic tail growth system
- Tail follows previous head positions

---

### 💀 Collision System
- Game ends if snake bites itself
- Self-collision detection implemented

---

### 🌍 Screen Wrapping
- No wall collision death
- If snake crosses:
  - Right → appears on left
  - Left → appears on right
  - Top → appears at bottom
  - Bottom → appears at top

---

### 🧱 Game Layout
- Clean bordered UI
- 20x20 grid
- Live score display
- Start screen with title: **Snake King**

---

## 🛠 Technologies Used

- C++
- `iostream`
- `conio.h`
- `Windows.h`
- Console rendering
- Basic game loop architecture

---

## 🧠 Concepts Used

- Enums
- Global variables
- Arrays for tail storage
- Game loop structure
- Real-time input handling
- Collision detection logic
- Random number generation
- 2D grid rendering

---

## ▶️ How to Run

### Compile:
```bash
g++ snake.cpp -o snake
