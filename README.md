# Breakout 🕹️

A modern clone of the classic Breakout game, built with **Flutter** and the **Flame** game engine. This project focuses on core game development concepts such as the game loop, component-based architecture, and collision detection.

## 🚀 Live Demo
The game is deployed and playable in your browser here:
**[https://matteocivitillo.github.io/Breakout/](https://matteocivitillo.github.io/Breakout/)**

---

## ✨ Features
* **Flame Engine**: Built using `FlameGame` to manage the game life cycle.
* **Component System**: Modular game elements including the ball, bat, and bricks.
* **Collision Detection**: Real-time physics handling for ball bounces and brick destruction.
* **Dynamic UI**: Overlays for game states like "Welcome", "Game Over", and "Won".
* **Score Tracking**: Live score updates using `ValueNotifier`.
* **Animations**: Visual effects and smooth transitions for an enhanced player experience.

---

## 🛠️ Project Structure
The code is organized into a clean, modular directory structure:

* `lib/src/components/`: Contains core game objects like `ball.dart`, `bat.dart`, and `brick.dart`.
* `lib/src/widgets/`: Handles Flutter UI elements such as `score_card.dart` and `overlay_screen.dart`.
* `lib/brick_breaker.dart`: The main game logic and state management.
* `lib/main.dart`: The entry point for the application.

---

## 💻 Getting Started

1.  **Prerequisites**: Ensure you have the Flutter SDK installed on your machine.
2.  **Clone the Repo**:
    ```bash
    git clone [https://github.com/matteocivitillo/Breakout.git](https://github.com/matteocivitillo/Breakout.git)
    ```
3.  **Install Dependencies**:
    ```bash
    flutter pub get
    ```
4.  **Run Locally**:
    ```bash
    flutter run -d chrome
    ```

---

## 📜 Credits
This project was developed as part of a Flutter codelab to master game development with Flame.
