# 🪓 TimberMan

A fast-paced, arcade-style 2D game built with **C++** and **SFML**. Chop the tree as fast as you can — but dodge the branches or get squished!

---

## 🎮 Gameplay

- Press **← Left Arrow** or **→ Right Arrow** to chop the tree from that side.
- Each chop earns you **+1 score** and adds a small amount of time.
- Avoid branches — if a branch is on your side when you chop, you're **SQUISHED!**
- A red **time bar** at the bottom depletes over time — run out and it's **Game Over**.
- Press **Enter** to start or restart the game.
- Press **Escape** to quit.

---

## 📸 Assets

| Type       | Files                                                                 |
|------------|-----------------------------------------------------------------------|
| 🖼️ Graphics | `background.png`, `tree.png`, `player.png`, `branch.png`, `axe.png`, `log.png`, `bee.png`, `cloud.png`, `rip.png` |
| 🔊 Sounds   | `chop.wav`, `death.wav`, `out_of_time.wav`                           |
| 🔤 Font     | `KOMIKAP_.ttf` (Komika Poster)                                       |

---

## 🛠️ Prerequisites

### 1. C++ Compiler

You need a C++ compiler that supports **C++11** or later.

- **Windows**: [MinGW-w64](https://www.mingw-w64.org/) (includes `g++`) or MSVC via Visual Studio
- **Linux**: `g++` via `build-essential`
- **macOS**: `clang++` via Xcode Command Line Tools

### 2. SFML (Simple and Fast Multimedia Library)

This game uses **SFML 2.x** for graphics, audio, and windowing.

#### 🪟 Windows (MinGW)

1. Download SFML 2.x from [https://www.sfml-dev.org/download.php](https://www.sfml-dev.org/download.php)
   - Choose the version matching your MinGW architecture (32-bit or 64-bit).
2. Extract it (e.g., to `C:\SFML\`).
3. Place the SFML DLLs alongside your compiled executable.

#### 🐧 Linux (Ubuntu/Debian)

```bash
sudo apt update
sudo apt install libsfml-dev
```

#### 🍎 macOS (Homebrew)

```bash
brew install sfml
```

---

## 🚀 Build & Run

### 🪟 Windows (MinGW g++)

```bash
g++ timber.cpp -o timber -I"C:/SFML/include" -L"C:/SFML/lib" -lsfml-graphics -lsfml-window -lsfml-audio -lsfml-system
```

> Replace `C:/SFML` with the actual path where you extracted SFML.
> Then copy the required `.dll` files from `C:/SFML/bin/` to the same folder as `timber.exe`.

```bash
timber.exe
```

### 🐧 Linux

```bash
g++ timber.cpp -o timber -lsfml-graphics -lsfml-window -lsfml-audio -lsfml-system
./timber
```

### 🍎 macOS

```bash
g++ timber.cpp -o timber -lsfml-graphics -lsfml-window -lsfml-audio -lsfml-system
./timber
```

---

## 📁 Project Structure

```
TimberMan/
├── timber.cpp          # Main game source file
├── graphics/           # Sprite and background images
│   ├── background.png
│   ├── tree.png
│   ├── player.png
│   ├── branch.png
│   ├── axe.png
│   ├── log.png
│   ├── bee.png
│   ├── cloud.png
│   └── rip.png
├── sound/              # Game sound effects
│   ├── chop.wav
│   ├── death.wav
│   └── out_of_time.wav
├── font/               # Game font
│   └── KOMIKAP_.ttf
└── README.md
```

---

## 📦 Dependencies Summary

| Dependency | Version  | Purpose                        |
|------------|----------|--------------------------------|
| `g++`      | C++11+   | Compiling the source code      |
| `SFML`     | 2.x      | Graphics, Audio, Window, Input |

---

## 📝 Notes

- The game runs in **fullscreen** at **1920×1080** resolution. Make sure your display supports this resolution.
- All asset folders (`graphics/`, `sound/`, `font/`) must be in the **same directory** as the compiled executable.

---

## 📜 License

This project is open source and free to use for educational purposes.
