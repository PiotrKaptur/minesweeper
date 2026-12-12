# Minesweeper – English Version

A web application inspired by the classic Minesweeper
game known from the Windows operating system.

## 1. Functional Requirements

- Start a new game.
- Select a difficulty level.
- Generate a game board with randomly placed mines.
- Reveal individual cells.
- Automatically reveal adjacent empty cells.
- Mark cells with flags or question marks and remove
  markings.
- Display the remaining mine count.
- Measure the game duration.
- Detect victory and defeat conditions.
- Restart the game.
- Store game results in a database.

## 2. Non-functional Requirements

### 2.1. Performance

- The application should provide smooth gameplay
  regardless of the selected difficulty level.
- The interface should respond quickly to player actions.
- The target response time from a player's move to
  the interface update should not exceed 200 ms
  in a local environment.

### 2.2. Reliability

- The application should operate reliably during gameplay.
- Invalid user actions should not cause application crashes.
- The system should handle communication errors involving
  the server and the database.

### 2.3. Security

- Data submitted to the REST API should be validated.
- The application should be protected against SQL injection.
- Database credentials should not be stored directly
  in the source code.
- Users should not be able to manipulate game results
  by modifying API requests.

### 2.4. Usability

- The user interface should be clear and intuitive.
- Game controls should be similar to those of
  classic Minesweeper.
- Information about the current game state should
  be presented clearly and unambiguously.

### 2.5. Maintainability

- The source code should be readable, modular,
  and well-organized.
- The implementation should follow SOLID principles.
- Business logic should be separated from the user
  interface and the data access layer.
- The architecture should support future application
  extensions without requiring a complete system redesign.

### 2.6. Testability

- The game logic should support unit testing independently
  of the user interface and the database.
- The core game mechanics and algorithms should
  be covered by unit tests.
- The application structure should facilitate
  error detection and debugging.

## 3. Technical Requirements

- Frontend: Vue.js 3 with class validator library
- Backend: NestJS
- Programming language: TypeScript
- Class-based component library: vue-facing-decorator
- UI component library: Vuetify
- Communication: REST API
- Database: PostgreSQL
- Data access: Drizzle ORM
- Validation: Zod
- Programming principles: SOLID
- Code linting: Oxlint
- Code formatting: Oxfmt
- Testing:
  - Frontend unit and component tests: Vitest
  - Backend unit tests: Jest
  - Integration tests
  - End-to-End (E2E) tests
  - Regression tests
- Modeling: UML class diagram and Entity Relationship Diagram (ERD) – Draw.io
- Containerization: Docker, Docker Compose
- CI/CD: GitHub Actions
- Algorithms:
  - Random sampling without replacement – randomly placing mines on the board without duplicating their positions.
  - Two-dimensional array traversal (2D) – game board processing and analysis.
  - Neighbor detection – identifying up to eight adjacent cells and counting neighboring mines.
  - Flood Fill – automatically revealing empty areas of the board and their bordering numbered cells.
  - BFS (Breadth-First Search) – iterative implementation of the Flood Fill algorithm using a queue.
  - Game termination checks – detecting victory or defeat conditions.
- Version control: Git
- Project management: GitHub Projects

## 4. Project Status

Requirements analysis and project planning.




-----------------------------------------------------

# Saper – wersja polska

Aplikacja internetowa inspirowana klasyczną grą Saper
znaną z systemu Windows.

## 1. Wymagania funkcjonalne

- Rozpoczęcie nowej rozgrywki.
- Wybór poziomu trudności.
- Generowanie planszy z losowo rozmieszczonymi minami.
- Odkrywanie pojedynczych pól.
- Automatyczne odkrywanie sąsiadujących pustych pól.
- Oznaczanie pól flagą lub znakiem zapytania oraz usuwanie oznaczeń.
- Wyświetlanie liczby pozostałych min.
- Pomiar czasu rozgrywki.
- Wykrywanie zwycięstwa i przegranej.
- Ponowne rozpoczęcie rozgrywki.
- Zapisywanie wyników rozgrywek w bazie danych.

## 2. Wymagania niefunkcjonalne

### 2.1. Wydajność (Performance)
- Aplikacja powinna zapewniać płynną rozgrywkę
  niezależnie od wybranego poziomu trudności.
- Interfejs powinien szybko reagować na działania gracza.
- Docelowy czas od wykonania ruchu do aktualizacji
  interfejsu powinien wynosić do 200 ms w środowisku
  lokalnym.

### 2.2. Niezawodność (Reliability)
- Aplikacja powinna działać stabilnie podczas rozgrywki.
- Nieprawidłowe działania użytkownika nie powinny
  powodować awarii aplikacji.
- System powinien obsługiwać błędy komunikacji
  z serwerem oraz bazą danych.

### 2.3. Bezpieczeństwo (Security)
- Dane przekazywane do REST API powinny podlegać
  walidacji.
- Aplikacja powinna być zabezpieczona przed SQL Injection.
- Dane dostępowe do bazy danych nie powinny być
  przechowywane bezpośrednio w kodzie źródłowym.
- Użytkownik nie powinien mieć możliwości manipulowania
  wynikami rozgrywki poprzez modyfikację żądań API.

### 2.4. Użyteczność (Usability)
- Interfejs użytkownika powinien być czytelny i intuicyjny.
- Obsługa gry powinna być zbliżona do klasycznego Sapera.
- Informacje o stanie rozgrywki powinny być
  przedstawiane w jednoznaczny sposób.

### 2.5. Łatwość utrzymania kodu (Maintainability)
- Kod powinien być czytelny, modularny i uporządkowany.
- Implementacja powinna przestrzegać zasad SOLID.
- Logika biznesowa powinna być oddzielona od interfejsu
  użytkownika oraz warstwy dostępu do danych.
- Architektura powinna umożliwiać dalszą rozbudowę
  aplikacji bez konieczności przebudowy całego systemu.

### 2.6. Testowalność (Testability)
- Logika gry powinna umożliwiać wykonywanie testów
  jednostkowych niezależnie od interfejsu użytkownika
  i bazy danych.
- Najważniejsze mechanizmy oraz algorytmy gry powinny
  zostać objęte testami jednostkowymi.
- Struktura aplikacji powinna umożliwiać łatwe
  wykrywanie i lokalizowanie błędów.

## 3. Wymagania techniczne

- Frontend: Vue.js 3 with class validator library
- Backend: NestJS
- Język programowania: TypeScript
- Biblioteka komponentów klasowych: vue-facing-decorator
- Biblioteka komponentów interfejsu użytkownika: Vuetify
- Komunikacja: REST API
- Baza danych: PostgreSQL
- Dostęp do danych: Drizzle ORM
- Walidacja: Zod
- Zasady programowania: SOLID
- Analiza jakości kodu: Oxlint
- Formatowanie kodu: Oxfmt
- Testowanie:
  - Testy jednostkowe i komponentowe frontendu: Vitest
  - Testy jednostkowe backendu: Jest
  - Testy integracyjne
  - Testy End-to-End (E2E)
  - Testy regresji
- Modelowanie: diagram klas UML oraz diagram ERD – Draw.io
- Konteneryzacja: Docker, Docker Compose
- CI/CD: GitHub Actions
- Algorytmy:
  - Losowanie bez powtórzeń – losowe rozmieszczanie min na planszy bez powielania ich pozycji.
  - Przeszukiwanie tablic dwuwymiarowych (2D) – obsługa i analiza planszy.
  - Wyszukiwanie sąsiadów – identyfikacja maksymalnie ośmiu sąsiednich pól i zliczanie znajdujących się na nich min.
  - Flood Fill – automatyczne odkrywanie pustych obszarów planszy i graniczących z nimi pól liczbowych.
  - BFS (Breadth-First Search) – iteracyjna realizacja algorytmu Flood Fill z wykorzystaniem kolejki.
  - Weryfikacja warunków zakończenia gry – wykrywanie zwycięstwa lub przegranej.
- Kontrola wersji: Git
- Zarządzanie projektem: GitHub Projects

## 4. Status projektu

Analiza wymagań i planowanie projektu.
