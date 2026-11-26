# Treasure Hunt Grid Game

A desktop grid-based treasure-hunting game built with **Java** and **JavaFX**. The player selects a difficulty, guesses grid cells, and receives distance-based hints until the hidden treasure is found.

## Features

- Three difficulty levels: Easy (4×4), Medium (5×5), and Hard (6×6).
- Random treasure placement for each game.
- Feedback after each guess, including proximity hints.
- Attempt counter and best score per difficulty.
- Persistent score history stored locally in `scores.txt`.
- JavaFX graphical user interface.

## Technologies and concepts

- Java (project configured for JDK 21)
- JavaFX
- Object-Oriented Programming (OOP)
- Model–View–Controller (MVC)-style separation
- Strategy design pattern for the hint system
- File I/O for saving and reading scores

## Project structure

```text
TreasureHuntGridGame/
├── src/
│   ├── TreasureHuntApp.java
│   ├── GameView.java
│   ├── GameController.java
│   ├── GameModel.java
│   ├── Difficulty.java
│   ├── Position.java
│   ├── GameResult.java
│   ├── ScoreFile.java
│   ├── HintStrategy.java
│   └── SimpleHintStrategy.java
├── .gitignore
└── README.md
```

## Requirements

- JDK 21
- JavaFX SDK compatible with your JDK
- An IDE configured to run JavaFX applications (such as Apache NetBeans or IntelliJ IDEA)

## Running the project

1. Install JDK 21 and a compatible JavaFX SDK.
2. Configure JavaFX in your IDE and add the JavaFX modules required by your setup (the application uses JavaFX controls).
3. Open the project in your IDE, configure the run classpath/module path for JavaFX, and run `TreasureHuntApp.java`.

> Note: JavaFX is not included in the JDK. Its SDK must be installed and configured separately. The original project was created as a NetBeans JavaFX project; IDE-specific generated build files and local machine settings are not included in this repository.

## How to play

1. Enter your player name.
2. Choose a difficulty level.
3. Select cells in the grid to search for the treasure.
4. Read the hint after each incorrect guess and keep trying until you find the treasure.
5. View saved scores and the best result for the selected difficulty.

## Screenshots and manual test evidence

The following screenshots document the manual tests performed on the game:

| Test case | Evidence |
|---|---|
| Start screen | Initial game window before starting a session. |
| Wrong guess | An incorrect cell selection is marked on the grid and the attempt counter updates. |
| Treasure found | The game reports a successful result and displays the final attempt count. |
| Saved score file | The winning result is stored in the local `scores.txt` file. |

![Manual test evidence](screenshots/manual-test-evidence.png)

## Notes

- Scores are saved locally in `scores.txt`, which is created when the game records its first winning result.
- This repository contains the Java source code and project documentation. No prebuilt binaries are included.

- 
### Manual Test Evidence

![Manual Test Evidence](manual-test-evidence.png)

