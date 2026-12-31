# Mine Sweeper: Two-Player Java Desktop Game

A cooperative take on Minesweeper built with **Java Swing**. Two players alternate turns on separate boards while sharing one score and one pool of hearts, with question cells, surprise cells and hints. Developed as a team project.

## Gallery

<table>
<tr>
<td width="50%" valign="top"><a href="screenshots/main-menu.png"><img src="screenshots/main-menu.png" alt="Main menu" width="100%"></a><br><b>Main menu</b><br>Start a game, open the game history or manage questions.</td>
<td width="50%" valign="top"><a href="screenshots/new-game.png"><img src="screenshots/new-game.png" alt="New game" width="100%"></a><br><b>New game</b><br>Enter both player names and choose a difficulty.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="screenshots/game-board.png"><img src="screenshots/game-board.png" alt="Two-board gameplay" width="100%"></a><br><b>Two-board gameplay</b><br>Players take turns on separate boards with shared score and hearts.</td>
<td width="50%" valign="top"><a href="screenshots/hint.png"><img src="screenshots/hint.png" alt="Hint" width="100%"></a><br><b>Hint</b><br>Once per player: the number of mines in a highlighted row or column.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="screenshots/question-confirm.png"><img src="screenshots/question-confirm.png" alt="Question cell" width="100%"></a><br><b>Question cell</b><br>A question costs points and must be confirmed first.</td>
<td width="50%" valign="top"><a href="screenshots/question-feedback.png"><img src="screenshots/question-feedback.png" alt="Answer feedback" width="100%"></a><br><b>Answer feedback</b><br>The answer changes score and hearts.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="screenshots/surprise.png"><img src="screenshots/surprise.png" alt="Surprise cell" width="100%"></a><br><b>Surprise cell</b><br>Pay to open a random good or bad surprise.</td>
<td width="50%" valign="top"><a href="screenshots/score-warning.png"><img src="screenshots/score-warning.png" alt="Negative score warning" width="100%"></a><br><b>Negative score warning</b><br>Players are warned when the shared score drops below zero.</td>
</tr>
</table>

<details>
<summary><b>End of game and rules</b></summary>

<table>
<tr>
<td width="50%" valign="top"><a href="screenshots/victory.jpg"><img src="screenshots/victory.jpg" alt="Victory" width="100%"></a><br><b>Victory</b><br>Remaining hearts are converted into bonus points.</td>
<td width="50%" valign="top"><a href="screenshots/defeat-hearts.jpg"><img src="screenshots/defeat-hearts.jpg" alt="Out of hearts" width="100%"></a><br><b>Out of hearts</b><br>The shared hearts have run out.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="screenshots/defeat-score.png"><img src="screenshots/defeat-score.png" alt="Score limit reached" width="100%"></a><br><b>Score limit reached</b><br>The shared score reached the negative limit.</td>
<td width="50%" valign="top"><a href="screenshots/game-rules.png"><img src="screenshots/game-rules.png" alt="Game rules" width="100%"></a><br><b>Game rules</b><br>The rules are available inside the game.</td>
</tr>
</table>

</details>

<details>
<summary><b>Question management</b></summary>

<table>
<tr>
<td width="50%" valign="top"><a href="screenshots/question-manager.png"><img src="screenshots/question-manager.png" alt="Question manager" width="100%"></a><br><b>Question manager</b><br>Password-protected screen to browse and search questions.</td>
<td width="50%" valign="top"><a href="screenshots/add-question.png"><img src="screenshots/add-question.png" alt="Add a question" width="100%"></a><br><b>Add a question</b><br>Four options, a difficulty level and the correct answer.</td>
</tr>
<tr>
<td width="50%" valign="top"><a href="screenshots/edit-question.png"><img src="screenshots/edit-question.png" alt="Edit a question" width="100%"></a><br><b>Edit a question</b><br>Input is validated and duplicate IDs are rejected.</td>
<td width="50%" valign="top"><a href="screenshots/delete-questions.png"><img src="screenshots/delete-questions.png" alt="Delete questions" width="100%"></a><br><b>Delete questions</b><br>Select and remove one or more questions.</td>
</tr>
</table>

</details>

## Highlights

- **Layered structure:** `Model`, `controller` and `view` packages.
- **Object-oriented design:** a polymorphic `Cell` hierarchy and a `CellFactory`.
- **Persistence:** a CSV question bank and a game history file.
- **Testing:** JUnit test classes for game creation, flags, questions and input validation.

## How to play

On your turn, reveal a cell (left-click) or flag it (right-click). A safe reveal or a correct flag earns points, a wrong flag costs 3 points, and revealing a mine costs a heart. Triggering an already flagged cell removes the flag and reveals it.

| | Easy | Medium | Hard |
|---|:---:|:---:|:---:|
| Board size | 9×9 | 13×13 | 16×16 |
| Mines per board | 10 | 26 | 44 |
| Question / surprise cells | 6 / 2 | 7 / 3 | 11 / 4 |
| Starting hearts (maximum 10) | 10 | 8 | 6 |
| Question / surprise cost | 5 | 8 | 12 |
| Surprise points (+/-) | 8 | 12 | 16 |
| Negative score limit | -30 | -40 | -60 |

The game is won when all mines on one board are discovered, or all its safe cells are revealed. It is lost when the hearts run out or the score reaches the limit.

## 🎮 Download & Play

Download the ready-to-run Java game:

[⬇️ Download Mine Sweeper – Version 1.0](https://github.com/Mayson-S/MineSweeper-Java-Game/releases/tag/v1.0)

**Requirements:** Java 17 or later.

No source code compilation required.

## Run locally

### Requirements
- Java Development Kit (JDK) 17 or newer.
- Git (to clone the repository).

### 1. Clone the repository

```bash
git clone https://github.com/Mayson-S/MineSweeper-Java-Game.git
cd MineSweeper-Java-Game
```

### 2. Compile the source code

**Linux / macOS:**

```bash
mkdir -p out
javac -encoding UTF-8 -d out $(find src -name '*.java')
```

**Windows PowerShell:**

```powershell
New-Item -ItemType Directory -Force out | Out-Null
$files = Get-ChildItem -Recurse src -Filter *.java | ForEach-Object { $_.FullName }
javac -encoding UTF-8 -d out $files
```

### 3. Run the game

**Linux / macOS:**

```bash
java -cp "out:src" view.FirstScreen
```

**Windows PowerShell:**

```powershell
java -cp "out;src" view.FirstScreen
```

Run all commands from the repository root directory.

## Tests

The tests in `test/` use JUnit 4 and JUnit 5. There is no Maven or Gradle setup yet, so add both libraries in your IDE before running them.
