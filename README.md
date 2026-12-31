# Mine Sweeper – Java Desktop Game

A two-player desktop Minesweeper game built with **Java Swing**. It combines classic mine detection with question-based gameplay, configurable difficulty, player turns, scoring, and game-history features.

## Features

- Two-player gameplay with alternating turns.
- Easy, Medium, and Hard difficulty levels.
- Mine detection, cell revealing, and flagging.
- Question-based cells and a question-management interface.
- Player scoring, shared lives, and end-of-game result screens.
- Game rules and game-history screens.
- Background music controls.

## Screenshots

The supplied archive did not contain separate screenshots. Add genuine screenshots captured from the running application to `screenshots/` and uncomment/update the examples below.

<!--
| Main menu | Game board |
|:---:|:---:|
| ![Main menu](screenshots/main-menu.png) | ![Game board](screenshots/game-board.png) |

| Question manager | Results |
|:---:|:---:|
| ![Question manager](screenshots/question-manager.png) | ![Results](screenshots/results.png) |
-->

## Technology Stack

- Java (source uses modern switch expressions; use **JDK 17 or newer**)
- Java Swing / AWT for the desktop user interface
- Java Sound API for audio playback
- Object-oriented design with Model, View, and Controller packages
- JUnit-based test sources (both JUnit 4 and JUnit 5 imports are present)

## Project Structure

```text
MineSweeper/
├── src/
│   ├── Model/          # Game domain, board, cells, and game data
│   ├── controller/     # Game and question-management logic
│   ├── view/           # Swing screens and UI components
│   └── resource/       # Images, audio, and question data
├── test/               # Automated test source files
├── screenshots/        # Application screenshots for this README
├── Questions.csv       # Editable question bank
└── README.md
```

## Run Locally

### Requirements

- JDK 17 or newer
- A desktop environment that supports Java Swing

### Compile

From the repository root:

```bash
mkdir -p out
javac -encoding UTF-8 -d out $(find src -name '*.java')
```

### Launch

Linux/macOS:

```bash
java -cp out:src view.FirstScreen
```

Windows Command Prompt:

```bat
java -cp out;src view.FirstScreen
```

Keep `src/resource/` available on the runtime classpath because the application loads images and audio from `/resource/`.

## Tests

Test source files are in `test/`. They use both JUnit 4 and JUnit 5 APIs, so configure the corresponding JUnit dependencies in your IDE or build system before running them. The supplied archive does not include a reproducible Maven or Gradle test configuration; test execution is not claimed as verified.

## Notes

- `src/resource/history.txt` is intentionally initialized empty. The supplied archive contained historical player names and game records; those records were excluded from this public portfolio version.
- Review the licensing and ownership of bundled audio and image assets before making the repository public.
- Compiled `.class` files, IDE-specific build output, and the prebuilt JAR are excluded. Generate build artifacts locally.

## Author

Add your preferred name and professional links here before publishing.
