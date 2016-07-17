## Conquer the Nine

Conquer the is a solar system shoot-em-up game, being developed in C++.

### Game States

Planned states of the game can be viewed in the following diagram. Blue labels indicate state change conditions, and summarized after the diagram.

[[https://github.com/abekkine/conquer-the-nine/blob/master/Docs/gameStates.png|alt=states]]

* **A0** - To MENU state, right after game initialization.
* **A1** - When NEW GAME selected from MENU.
* **A2** - Right after new game is initialized.
* **B1** - When SETTINGS selected from MENU.
* **B2** - When BACK selected from SETTINGS.
* **B3** - When SAVE selected from SETTINGS.
* **B4** - Right after settings are saved.
* **C1** - When CONTINUE selected from MENU (CONTINUE option will be available if a save game exists).
* **C2** - Right after loading game completed.
* **D** - When QUIT selected from MENU.
* **E1** - When TEST selected from MENU.
* **E2** - When ESC key pressed from TEST view.
* **F1** - When PAUSE key pressed during GAME.
* **F2** - When QUIT selected in PAUSE menu.
* **F3** - Just after saving game completed.
* **G1** - If game is over during GAME.
* **G2** - If any key pressed during GAME OVER screen.

### Versions

* **v0.1** Implementation of basic framework,
* **v0.2** Fly through solar/stellar system with your ship.