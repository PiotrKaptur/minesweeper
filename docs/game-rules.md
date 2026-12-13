# Minesweeper – Game Rules

## English version

### 1. Difficulty Levels

The game provides three predefined difficulty levels.

| Parameter   | Beginner | Intermediate | Expert |
| ----------- | -------: | -----------: | -----: |
| Rows        |        9 |           15 |     20 |
| Columns     |        9 |           15 |     25 |
| Mines       |       10 |           35 |    110 |
| Total cells |       81 |          225 |    500 |
| Safe cells  |       71 |          190 |    390 |

Custom difficulty configuration is not supported.

### 2. Cell Revealing and Marking

- Left mouse click reveals a covered cell.
- Right mouse click changes the cell marking.
- Flagged cells cannot be revealed.
- Cells marked with a question mark can be revealed.
- Clicking an already revealed cell has no effect.
- Revealed cells cannot be marked.
- Each revealed safe cell displays the number of adjacent mines. Cells with zero adjacent mines are displayed as empty.

The marking cycle is:

Unmarked → Flagged → Question mark → Unmarked

The remaining mines counter is calculated as the total number of mines minus the number of flags placed.

Question marks do not affect the remaining mines counter.

### 3. Automatic Cell Revealing

- Revealing a cell with one or more adjacent mines reveals only that cell.
- Revealing a cell with zero adjacent mines triggers automatic revealing of adjacent cells.
- Each cell may have up to eight neighbours, including diagonal neighbours.
- Automatic revealing expands through connected cells with zero adjacent mines.
- Adjacent numbered cells are revealed, but the expansion does not continue through them.
- Flagged cells are excluded from automatic revealing.
- Cells marked with a question mark may be automatically revealed.
- Automatic revealing is implemented using the Flood Fill algorithm with Breadth-First Search (BFS).

### 4. Victory and Defeat Conditions

#### Victory

The player wins when all safe cells have been revealed.

Marking all mines with flags is neither required nor sufficient to win.

After victory:

- The timer stops.
- Board interactions are disabled.
- Remaining mines are automatically marked with flags.
- A victory message is displayed.
- The game result is saved to the database.

#### Defeat

The player loses when a cell containing a mine is revealed.

After defeat:

- The timer stops.
- Board interactions are disabled.
- All mine locations are revealed.
- The triggered mine is visually highlighted.
- A defeat message is displayed.
- The game result is saved to the database.

#### Game Status

| Status      | Description                                    |
| ----------- | ---------------------------------------------- |
| READY       | The game is waiting for the first cell reveal. |
| IN_PROGRESS | The game is in progress.                       |
| WON         | The player has won.                            |
| LOST        | The player has lost.                           |

### 5. Timer and Restart Behaviour

#### Game Timer

- The timer is initially set to zero.
- The timer starts when the first cell is revealed.
- Marking cells before the first reveal does not start the timer.
- The displayed timer is updated every second.
- The timer stops when the game ends.
- Restarting the game resets the timer.
- Changing the difficulty level resets the timer.
- The backend is responsible for calculating the game duration.
- The frontend is responsible for displaying the timer.
- There is no time limit.
- Pausing the game is not supported.

#### Game Restart

Restarting the game:

- Generates a new board with randomly distributed mines.
- Preserves the selected difficulty level.
- Resets all cells to their covered state.
- Removes all cell markings.
- Resets the remaining mines counter.
- Resets the timer.
- Sets the game status to READY.

Restarting is available at any time.

Abandoned games are not saved as completed game results.

### 6. First Move Behaviour

- Mines are randomly distributed when a new game is created.
- Each mine occupies a unique cell.
- Mine positions remain unchanged throughout the game.
- The first cell reveal starts the timer.
- The first revealed cell may contain a mine.
- Revealing a mine on the first move results in immediate defeat.
- Marking cells before the first reveal is allowed.
- First-click safety is not implemented.

---

## Wersja polska

### 1. Poziomy trudności

Gra udostępnia trzy predefiniowane poziomy trudności.

| Parametr        | Początkujący | Średniozaawansowany | Ekspert |
| --------------- | -----------: | ------------------: | ------: |
| Wiersze         |            9 |                  15 |      20 |
| Kolumny         |            9 |                  15 |      25 |
| Miny            |           10 |                  35 |     110 |
| Wszystkie pola  |           81 |                 225 |     500 |
| Bezpieczne pola |           71 |                 190 |     390 |

Samodzielna konfiguracja poziomu trudności nie jest obsługiwana.

### 2. Odkrywanie i oznaczanie pól

- Lewy przycisk myszy odkrywa zakryte pole.
- Prawy przycisk myszy zmienia oznaczenie pola.
- Pola oznaczone flagą nie mogą zostać odkryte.
- Pola oznaczone znakiem zapytania mogą zostać odkryte.
- Kliknięcie odkrytego pola nie powoduje żadnej reakcji.
- Odkryte pola nie mogą zostać oznaczone.
- Każde odkryte bezpieczne pole wyświetla liczbę sąsiadujących min. Pola bez sąsiadujących min są wyświetlane jako puste.

Cykl oznaczania pola:

Brak oznaczenia → Flaga → Znak zapytania → Brak oznaczenia

Licznik pozostałych min jest obliczany jako całkowita liczba min pomniejszona o liczbę ustawionych flag.

Znaki zapytania nie wpływają na licznik pozostałych min.

### 3. Automatyczne odkrywanie pól

- Odkrycie pola z co najmniej jedną sąsiadującą miną powoduje odkrycie wyłącznie tego pola.
- Odkrycie pola bez sąsiadujących min uruchamia automatyczne odkrywanie sąsiednich pól.
- Każde pole może mieć maksymalnie ośmiu sąsiadów, uwzględniając pola po przekątnej.
- Automatyczne odkrywanie rozprzestrzenia się przez połączone pola bez sąsiadujących min.
- Sąsiadujące pola liczbowe zostają odkryte, ale algorytm nie rozprzestrzenia się przez nie dalej.
- Pola oznaczone flagą są wykluczone z automatycznego odkrywania.
- Pola oznaczone znakiem zapytania mogą zostać automatycznie odkryte.
- Automatyczne odkrywanie jest realizowane za pomocą algorytmu Flood Fill z wykorzystaniem BFS (Breadth-First Search).

### 4. Warunki zwycięstwa i przegranej

#### Zwycięstwo

Gracz wygrywa, gdy wszystkie bezpieczne pola zostaną odkryte.

Oznaczenie wszystkich min flagami nie jest ani wymaganym, ani wystarczającym warunkiem zwycięstwa.

Po zwycięstwie:

- Licznik czasu zostaje zatrzymany.
- Interakcje z planszą zostają zablokowane.
- Pozostałe miny zostają automatycznie oznaczone flagami.
- Wyświetlany jest komunikat o zwycięstwie.
- Wynik rozgrywki zostaje zapisany w bazie danych.

#### Przegrana

Gracz przegrywa w momencie odkrycia pola zawierającego minę.

Po przegranej:

- Licznik czasu zostaje zatrzymany.
- Interakcje z planszą zostają zablokowane.
- Położenie wszystkich min zostaje ujawnione.
- Mina powodująca przegraną zostaje wizualnie wyróżniona.
- Wyświetlany jest komunikat o przegranej.
- Wynik rozgrywki zostaje zapisany w bazie danych.

#### Stany rozgrywki

| Stan        | Opis                                    |
| ----------- | --------------------------------------- |
| READY       | Gra oczekuje na pierwsze odkrycie pola. |
| IN_PROGRESS | Rozgrywka jest w toku.                  |
| WON         | Gracz zwyciężył.                        |
| LOST        | Gracz przegrał.                         |

### 5. Zachowanie licznika czasu i restartu

#### Licznik czasu

- Początkowa wartość licznika wynosi zero.
- Pomiar czasu rozpoczyna się podczas pierwszego odkrycia pola.
- Oznaczanie pól przed pierwszym odkryciem nie uruchamia pomiaru czasu.
- Wyświetlana wartość licznika jest aktualizowana co sekundę.
- Licznik zatrzymuje się po zakończeniu rozgrywki.
- Restart gry zeruje licznik czasu.
- Zmiana poziomu trudności zeruje licznik czasu.
- Backend odpowiada za obliczanie czasu rozgrywki.
- Frontend odpowiada za wyświetlanie licznika czasu.
- Rozgrywka nie posiada limitu czasu.
- Pauzowanie rozgrywki nie jest obsługiwane.

#### Restart rozgrywki

Restart gry:

- Generuje nową planszę z losowo rozmieszczonymi minami.
- Zachowuje wybrany poziom trudności.
- Przywraca wszystkie pola do stanu zakrytego.
- Usuwa wszystkie oznaczenia pól.
- Przywraca początkową wartość licznika pozostałych min.
- Zeruje licznik czasu.
- Ustawia stan rozgrywki na READY.

Restart jest dostępny w dowolnym momencie.

Przerwane rozgrywki nie są zapisywane jako wyniki zakończonych gier.

### 6. Zachowanie podczas pierwszego ruchu

- Miny są losowo rozmieszczane podczas tworzenia nowej gry.
- Każda mina zajmuje unikalne pole.
- Rozmieszczenie min pozostaje niezmienne przez całą rozgrywkę.
- Pierwsze odkrycie pola uruchamia licznik czasu.
- Pierwsze odkryte pole może zawierać minę.
- Odkrycie miny podczas pierwszego ruchu powoduje natychmiastową przegraną.
- Oznaczanie pól przed pierwszym odkryciem jest dozwolone.
- Zabezpieczenie pierwszego ruchu nie jest implementowane.
