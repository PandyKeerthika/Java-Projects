# 📦 Java Projects Collections — Complete Documentation

> A comprehensive collection of **150+ Java (and some Python/JS) projects** ranging from simple console apps to full-stack management systems and games.

---

## 📋 Table of Contents

- [Overview](#overview)
- [How to Run Java Projects](#how-to-run-java-projects)
- [Project Index](#project-index)
  - [🎮 Games](#-games)
  - [🏦 Banking & Finance](#-banking--finance)
  - [🏫 Management Systems](#-management-systems)
  - [🧮 Calculators & Converters](#-calculators--converters)
  - [🔐 Security & Encryption](#-security--encryption)
  - [📚 Algorithms & Data Structures](#-algorithms--data-structures)
  - [🌐 Networking & Backend](#-networking--backend)
  - [🐍 Python Projects](#-python-projects)
  - [🌍 Web / JS Projects](#-web--js-projects)
  - [🛠️ Utility & Miscellaneous](#-utility--miscellaneous)
- [Technologies Used](#technologies-used)
- [Contributing](#contributing)

---

## Overview

This repository is a curated collection of projects contributed by multiple developers. Each project is self-contained in its own folder and demonstrates specific Java programming concepts, OOP principles, GUI development, networking, or system design.

**Language breakdown:**
- ☕ **Java** — majority of projects (console & GUI)
- 🐍 **Python** — select utility/script projects
- 🌐 **JavaScript / HTML / CSS** — a few frontend projects

---

## How to Run Java Projects

### Prerequisites
- Java JDK 8 or higher installed
- `javac` and `java` available in your system PATH

### Compile & Run (Console Apps)
```bash
# Navigate into the project folder
cd "ProjectName"

# Compile
javac *.java

# Run (replace MainClass with the main class name)
java MainClass
```

### For Maven Projects (pom.xml present)
```bash
mvn compile
mvn exec:java -Dexec.mainClass="com.example.MainClass"
```

### For NetBeans Projects (.iml / nbproject present)
Open the folder directly in **IntelliJ IDEA** or **NetBeans IDE** and run from the IDE.

### For Java Swing GUI Projects
Compile and run the same way — a window will open automatically.

---

## Project Index

---

### 🎮 Games

---

#### 2048
**Location:** `2048/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** Implementation of the popular 2048 sliding-tile puzzle game. Tiles slide across the board and combine when they match. The goal is to create a tile with the value 2048.  
**How to Run:** Compile and run the main class.

---

#### AI Riddle Game
**Location:** `AI Riddle Game/`  
**Language:** Java  
**Type:** Console  
**Description:** A console-based riddle game where the player answers riddles. Uses AI-style logic to present and evaluate answers.  
**How to Run:** `javac *.java && java Main`

---

#### Brick Breaker Game
**Location:** `Brick-Breaker-Game/`  
**Language:** Java (Maven project)  
**Type:** GUI (Swing)  
**Description:** A classic Brick Breaker / Breakout-style arcade game built with Java Swing. The player controls a paddle to bounce a ball and break bricks.  
**Key Files:** `src/` directory contains game logic. `pom.xml` for Maven build.  
**How to Run:**
```bash
mvn compile
mvn exec:java
```

---

#### Chess Game
**Location:** `ChessGame/`  
**Language:** Java  
**Type:** GUI (Swing)  
**Description:** A fully functional two-player chess game with a graphical board. Implements piece movement validation, special moves (castling, en passant), and game state tracking.  
**Files:**
| File | Purpose |
|------|---------|
| `ChessGameEngine.java` | Core game logic and move management |
| `ChessGameUI.java` | Graphical board rendering |
| `PieceValidation.java` | Validates legal moves for each piece |
| `SpecialMoves.java` | Handles castling, en passant, pawn promotion |

**How to Run:**
```bash
javac *.java
java ChessGameUI
```

---

#### Clue Simulator
**Location:** `Clue Simulator/`  
**Language:** Java  
**Type:** Console  
**Description:** A simulation of the classic board game Clue (Cluedo). Players make accusations and deductions to solve a mystery.  
**How to Run:** Compile all `.java` files and run the main class.

---

#### Correct Number Guess Game
**Location:** `Correct Number Guess Game/`  
**Language:** Java  
**Type:** Console  
**Description:** A number-guessing game where the player tries to guess a randomly generated number within a limited number of attempts.  
**How to Run:** `javac *.java && java Main`

---

#### Dice Simulator
**Location:** `Dice Simulator/`  
**Language:** Java  
**Type:** Console  
**Description:** Simulates rolling dice. Generates random results for one or more dice, useful for board game simulations.  
**How to Run:** `javac *.java && java Main`

---

#### Dino Game (Java)
**Location:** `Dino_Game_java/`  
**Language:** Java  
**Type:** GUI (Swing)  
**Description:** Recreation of the famous Chrome dinosaur runner game. The dino automatically runs and the player presses keys to jump over obstacles.  
**How to Run:** Compile and run the main class.

---

#### Guess The Number Game
**Location:** `Guess The Number Game/`  
**Language:** Java  
**Type:** Console  
**Description:** Classic number guessing game. The computer picks a random number and the player guesses until correct, with hints of "higher" or "lower."  
**How to Run:** Compile and run.

---

#### Guess the number
**Location:** `Guess the number/`  
**Language:** Java  
**Type:** Console  
**Description:** A variant of the number guessing game with similar gameplay.  
**How to Run:** `javac *.java && java Main`

---

#### GuessTheNumberGame
**Location:** `GuessTheNumberGame/`  
**Language:** Java  
**Type:** Console  
**Description:** Another implementation of the number guessing game.  
**How to Run:** Compile and run the single `.java` file.

---

#### Marvel Avengers Game
**Location:** `Marvel Avengers Game/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** A game themed around Marvel Avengers characters. Players interact with Avengers-themed scenarios and challenges.  
**How to Run:** Compile all source files and run the main class.

---

#### MineSweeper Using Python
**Location:** `MineSweeper Using Python/`  
**Language:** Python  
**Type:** Console  
**Description:** Python implementation of the classic Minesweeper game. Players uncover tiles and avoid hidden mines.  
**How to Run:** `python minesweeper.py`

---

#### Patience Game
**Location:** `Patience_game/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** A card-based patience (solitaire) game implemented in Java.  
**How to Run:** Compile and run the main class.

---

#### Pirate Adventure Game
**Location:** `Pirate_Adventure_Game/`  
**Language:** Java  
**Type:** Console  
**Description:** A text-based adventure game with a pirate theme. Players make choices to navigate through a pirate story with multiple outcomes.  
**How to Run:** Compile and run the main class.

---

#### Pong Game
**Location:** `Pong Game/`  
**Language:** Java  
**Type:** GUI (Swing)  
**Description:** Classic Pong arcade game with two paddles and a bouncing ball. Supports two-player mode with keyboard controls.  
**Files:**
| File | Purpose |
|------|---------|
| `PongGame.java` | Entry point |
| `GameFrame.java` | Window setup |
| `GamePanel.java` | Game loop and rendering |
| `Ball.java` | Ball movement and collision |
| `Paddle.java` | Paddle movement logic |
| `Score.java` | Score tracking |

**How to Run:**
```bash
javac *.java
java PongGame
```

---

#### Puzzle Game
**Location:** `Puzzle Game/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** A puzzle game implemented in Java. Players solve logic or tile-based puzzles.  
**How to Run:** Compile and run the main class.

---

#### Riddle Game
**Location:** `Riddle Game/`  
**Language:** Java  
**Type:** Console  
**Description:** Console-based riddle game where the player is presented with riddles and must enter correct answers.  
**How to Run:** `javac *.java && java Main`

---

#### RiddleQuestGame
**Location:** `RiddleQuestGame/`  
**Language:** Java  
**Type:** Console  
**Description:** Enhanced riddle game with multiple rounds and score tracking.  
**How to Run:** Compile and run.

---

#### Simple Adventure Game
**Location:** `Simple Adventure Game/`  
**Language:** Java  
**Type:** Console  
**Description:** A simple text-based adventure game where players navigate through rooms and make decisions.  
**How to Run:** `javac *.java && java Main`

---

#### Snake Game
**Location:** `Snake game/`  
**Language:** Java  
**Type:** GUI (Swing)  
**Description:** Classic Snake arcade game where the snake grows longer with each food item consumed. Game ends when the snake hits a wall or itself.  
**Files:**
| File | Purpose |
|------|---------|
| `snake.java` | Entry point |
| `board.java` | Game rendering and logic |

**How to Run:**
```bash
javac *.java
java snake
```

---

#### Tic Tac Toe Python
**Location:** `Tic Tac Toe Python/`  
**Language:** Python  
**Type:** Console  
**Description:** Python implementation of Tic Tac Toe for two players.  
**How to Run:** `python tictactoe.py`

---

#### Tic- Tac- Toe Game
**Location:** `Tic- Tac- Toe Game/`  
**Language:** Java  
**Type:** Console  
**Description:** Java console version of Tic Tac Toe.  
**How to Run:** Compile and run.

---

#### Tic-Tac-Toe
**Location:** `Tic-Tac-Toe/`  
**Language:** Java  
**Type:** Console  
**Description:** Standard Tic Tac Toe game with input validation and win detection.  
**How to Run:** `javac game.java && java game`

---

#### TicTacToe
**Location:** `TicTacToe/`  
**Language:** Java  
**Type:** Console  
**Description:** Single-file Tic Tac Toe implementation.  
**How to Run:** Compile and run.

---

#### TicTacToe Android apk
**Location:** `TicTacToe Android apk/`  
**Language:** Java (Android)  
**Type:** Android App  
**Description:** An Android application version of Tic Tac Toe. Contains APK and Android project source.  
**How to Run:** Open in Android Studio or sideload the APK onto an Android device.

---

#### Wack-a-mole-game
**Location:** `Wack-a-mole-game/`  
**Language:** Java  
**Type:** GUI  
**Description:** A Whack-a-Mole game where moles pop up randomly and the player clicks to whack them within a time limit.  
**How to Run:** Compile and run the main class.

---

#### Word Guess Game
**Location:** `Word Guess Game/`  
**Language:** Java  
**Type:** Console  
**Description:** A word guessing game (similar to Hangman) where the player guesses letters to reveal a hidden word.  
**How to Run:** `javac *.java && java Main`

---

#### Word Riddle Game
**Location:** `Word Riddle Game/`  
**Language:** Java  
**Type:** Console  
**Description:** Players are given clues to guess a hidden word within a set number of attempts.  
**How to Run:** Compile and run.

---

#### Water Gun Game
**Location:** `water_gun_game/`  
**Language:** Java  
**Type:** GUI  
**Description:** A shooting game where players target enemies with a water gun.  
**How to Run:** Compile and run the main class.

---

#### javagame
**Location:** `javagame/`  
**Language:** Java  
**Type:** GUI / Console  
**Description:** A miscellaneous Java game project.  
**How to Run:** Compile and run.

---

### 🏦 Banking & Finance

---

#### ATM
**Location:** `ATM/`  
**Language:** Java  
**Type:** Console  
**Description:** A console-based ATM simulator with login authentication, checking and savings account management.

**Features:**
- PIN-based login with pre-stored customer accounts
- Checking account: view balance, withdraw, deposit
- Savings account: view balance, withdraw, deposit
- Currency-formatted output (`$###,##0.00`)
- Input validation with exception handling

**Files:**
| File | Purpose |
|------|---------|
| `ATM.java` | Entry point, inherits from `OptionMenu` |
| `Account.java` | Account data model and transaction methods |
| `OptionMenu.java` | Menu navigation and login flow |

**Demo Accounts:**
| Customer Number | PIN |
|----------------|-----|
| 952141 | 191904 |
| 989947 | 717976 |

**How to Run:**
```bash
javac *.java
java ATM
```

---

#### ATM interface
**Location:** `ATM interface/`  
**Language:** Java  
**Type:** GUI  
**Description:** A graphical version of the ATM simulator with a Swing-based user interface for a more realistic ATM experience.  
**How to Run:** Compile and run the main GUI class.

---

#### Basic Bank System
**Location:** `Basic_Bank_System/`  
**Language:** Java  
**Type:** Console  
**Description:** A simplified bank account management system for creating accounts, depositing, withdrawing, and checking balances.  
**How to Run:** `javac *.java && java Main`

---

#### banking application
**Location:** `banking application/`  
**Language:** Java  
**Type:** Console  
**Description:** A basic banking application with account management features.  
**How to Run:** Compile and run the main class.

---

#### Budget Tracker project
**Location:** `Budget Tracker project/`  
**Language:** Java  
**Type:** Console  
**Description:** A personal budget tracking application. Users can log income and expenses, and view a summary of their financial status.  
**How to Run:** Compile and run.

---

#### Finance
**Location:** `Finance/`  
**Language:** Java  
**Type:** Console  
**Description:** A financial calculation utility — handles simple financial formulas such as interest, loan payments, or investment returns.  
**How to Run:** Compile and run.

---

#### Exchange Indian Currency
**Location:** `Exchange-Indian-Currency/`  
**Language:** Java  
**Type:** Console  
**Description:** Converts Indian currency denominations (₹500, ₹100, etc.) to make change for a given amount.  
**How to Run:** `javac *.java && java Main`

---

#### Currency Converter
**Location:** `Currency Converter/`  
**Language:** Java  
**Type:** Console  
**Description:** Converts between different world currencies using predefined exchange rates.  
**How to Run:** Compile and run.

---

#### Currency Converter using Java
**Location:** `Currency Converter using Java/`  
**Language:** Java  
**Type:** Console  
**Description:** Another currency converter implementation with a Java-based interface.  
**How to Run:** Compile and run.

---

#### currency Convertor
**Location:** `currency Convertor/`  
**Language:** Java  
**Type:** Console  
**Description:** Currency conversion utility project.  
**How to Run:** Compile and run.

---

#### Department-Wise Salary Calculation
**Location:** `Department-Wise Salary Calculation/`  
**Language:** Java  
**Type:** Console  
**Description:** Calculates employee salaries based on their department with different pay scales and deductions per department.  
**How to Run:** Compile all `.java` files and run the main class.

---

### 🏫 Management Systems

---

#### Student Management System
**Location:** `Student Management System/`  
**Language:** Java  
**Type:** Console  
**Description:** A comprehensive Java console application to manage student records.

**Features:**
- Add / Remove / Update / Search students
- Unique ID and name validation
- Sort by GPA, ID, Name, Year, or Department
- Filter by Age, GPA, Year, or Department
- Count total students and calculate average GPA
- Display top 5 students and failing students (GPA < 2.0)
- Generate performance summary

**Input Validation:**
| Field | Rule |
|-------|------|
| Name | Letters and spaces only |
| ID | Unique positive integer |
| Age | 0–100 |
| GPA | 0.0–4.0 |
| Year | First / Second / Third / Fourth |
| Department | CS / IS / AI / IT / DS |

**How to Run:**
```bash
javac *.java
java App
```

---

#### Admission Counselling System
**Location:** `Admission-counselling-system/`  
**Language:** Java  
**Type:** GUI / Console  
**Description:** A system to manage enrollment and counselling for students seeking admission to courses/programs. Admins can assign students to programs based on eligibility.  
**How to Run:** Compile all source files and run the main class.

---

#### Fee Management System
**Location:** `Fee Management System/`  
**Language:** Java  
**Type:** GUI / Desktop  
**Description:** A desktop application for managing student fee records — tracking payments, dues, and generating receipts.  
**How to Run:** Compile all files or open in IDE and run.

---

#### Fee-Management-System
**Location:** `Fee-Management-System/`  
**Language:** Java  
**Type:** GUI / Desktop  
**Description:** Extended version of the Fee Management System with more features and a complete GUI interface.  
**How to Run:** Compile and run through IDE.

---

#### Hospital Management System
**Location:** `Hospital Management System/`  
**Language:** Java  
**Type:** Web (JSP/Servlet)  
**Description:** A Java web-based hospital management system. Manages patients, doctors, appointments, and records.  
**How to Run:** Deploy `WebContent/` to a servlet container like Apache Tomcat.

---

#### E-Health Care Management
**Location:** `E-Health Care Management/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** An electronic health care management system for patient records, doctor assignments, and health status tracking.  
**How to Run:** Compile and run the main class.

---

#### Library Management
**Location:** `Library Management/`  
**Language:** Java  
**Type:** Console  
**Description:** A simple library management system that allows adding, searching, and issuing/returning books.  
**How to Run:** `javac *.java && java Project_3`

---

#### LibraryApp
**Location:** `LibraryApp/`  
**Language:** Java  
**Type:** Console  
**Description:** An extended library application with more comprehensive book and member management.  
**How to Run:** Compile and run.

---

#### LibraryMangement
**Location:** `LibraryMangement/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** Full-featured library management system with book cataloguing, member management and borrowing history.  
**How to Run:** Compile and run.

---

#### Restaurant Management System
**Location:** `Restaurant-management-system/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** Manages restaurant operations including menus, orders, tables, and billing.  
**How to Run:** Compile all source files and run the main class.

---

#### Shop Management System
**Location:** `Shop Management System/`  
**Language:** Java  
**Type:** Console  
**Description:** A shop inventory and sales management system — add products, process sales, and track inventory.  
**How to Run:** Compile and run.

---

#### Medical Store Shop System
**Location:** `Medical Store Shop System + Database + Jar Files/`  
**Language:** Java  
**Type:** GUI (with Database)  
**Description:** A full-featured medical store POS system with database integration. Manages medicines, stock, billing, and sales history.  
**Requirements:** MySQL or embedded database. JAR files included.  
**How to Run:** Set up the database, configure connection, and run via included JAR or compile from source.

---

#### Online Event Management System
**Location:** `Online Event Management System/`  
**Language:** Java  
**Type:** Web / Console  
**Description:** Manages online events — event creation, registration, attendee management, and scheduling.  
**How to Run:** Compile and run or deploy on a servlet container.

---

#### Online Voting System
**Location:** `Online Voting System/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** A simulated online voting system where voters can cast votes and results are tallied.  
**How to Run:** Compile and run the main class.

---

#### Online Book Store
**Location:** `Online Book Store/`  
**Language:** Java  
**Type:** Web / Console  
**Description:** An online bookstore system with catalog browsing, cart, and order management.  
**How to Run:** Compile or deploy the web components.

---

#### Lost and Found Application
**Location:** `Lost and found application/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** A lost and found management system where users can report lost items and search for found items.  
**How to Run:** Compile and run the main class.

---

#### Vehicle Management System
**Location:** `Vehicle Management System/`  
**Language:** Java  
**Type:** Console  
**Description:** Manages a fleet of vehicles — registration, assignment, maintenance tracking, and reporting.  
**How to Run:** `javac *.java && java Main`

---

#### Employee
**Location:** `Employee/`  
**Language:** Java  
**Type:** Console  
**Description:** Employee information management — add, update, remove, and display employee records.  
**How to Run:** Compile and run.

---

#### Diamond Shipping Project
**Location:** `Diamond shipping project/`  
**Language:** Java  
**Type:** Console  
**Description:** A shipping management system specifically designed for diamond/jewelry logistics, managing orders and deliveries.  
**How to Run:** Compile and run the main class.

---

#### Software Piracy Control
**Location:** `Software Piracy Control/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** A system to detect and manage software license validation, simulating anti-piracy checks.  
**How to Run:** Compile and run.

---

#### Women Safety App
**Location:** `Women-Safety-App-master/`  
**Language:** Java (Android)  
**Type:** Android App  
**Description:** An Android safety application for women with SOS alerts, location sharing, and emergency contacts.  
**How to Run:** Open in Android Studio and run on an emulator or device.

---

#### Billing System
**Location:** `Billing-system/`  
**Language:** Java  
**Type:** GUI  
**Description:** A billing and invoice generation system. Generate itemized bills for products/services.  
**How to Run:** Compile all source files and run the main class.

---

#### Quiz Management System
**Location:** `Quiz Management System/`  
**Language:** Java  
**Type:** Console  
**Description:** A quiz administration tool for creating, managing, and evaluating quizzes.  
**How to Run:** Compile and run.

---

#### TASK-1 (Online Reservation System)
**Location:** `TASK-1 (Online Reservation System)/`  
**Language:** Java  
**Type:** Console  
**Description:** An online reservation system for booking seats, rooms, or resources online.  
**How to Run:** Compile all source files and run the main class.

---

#### Task_Tracker
**Location:** `Task_Tracker/`  
**Language:** Java  
**Type:** Console  
**Description:** A personal task/to-do tracker — add, complete, delete, and list tasks.  
**How to Run:** Compile and run.

---

#### Task list
**Location:** `Task list/`  
**Language:** Java  
**Type:** Console  
**Description:** Implements a simple task list manager.  
**How to Run:** Compile and run.

---

### 🧮 Calculators & Converters

---

#### Calculator using Java
**Location:** `Calculator using Java/`  
**Language:** Java  
**Type:** GUI / Console  
**Description:** A general-purpose calculator built in Java. Supports basic arithmetic operations: addition, subtraction, multiplication, and division.  
**How to Run:**
```bash
javac *.java
java Calculator
```

---

#### Calculator-OOPS
**Location:** `Calculator-OOPS/`  
**Language:** Java  
**Type:** Console  
**Description:** Calculator implementation using Object-Oriented Programming principles. Each operation is encapsulated in its own class.  
**How to Run:** Compile and run.

---

#### Calculator-project
**Location:** `Calculator-project/`  
**Language:** Java  
**Type:** GUI  
**Description:** A GUI-based calculator with a clean Swing interface.  
**How to Run:** Compile and run the main class.

---

#### Scientific Calculator
**Location:** `Scientific Calculator/`  
**Language:** Java  
**Type:** GUI  
**Description:** A full-featured scientific calculator supporting trigonometric functions, logarithms, exponentiation, square roots, and other advanced operations.  
**How to Run:** Compile and run the main class.

---

#### Calorie Calculator
**Location:** `Calorie Calculator/`  
**Language:** Java  
**Type:** Console  
**Description:** Calculates daily calorie intake and expenditure based on user-provided data (BMR, activity level, food items).  
**How to Run:** Compile and run.

---

#### Temperature Converter
**Location:** `Temperature Converter/`  
**Language:** Java  
**Type:** Console  
**Description:** Converts temperatures between Celsius, Fahrenheit, and Kelvin.  
**How to Run:** `javac *.java && java Main`

---

#### TemperatureConverter
**Location:** `TemperatureConverter/`  
**Language:** Java  
**Type:** Console/GUI  
**Description:** Extended temperature converter with GUI support.  
**How to Run:** Compile and run.

---

#### BinaryDecimalConverto
**Location:** `BinaryDecimalConverto/`  
**Language:** Java  
**Type:** Console  
**Description:** Converts numbers between binary and decimal formats.  
**How to Run:** `javac *.java && java Main`

---

#### Conversion
**Location:** `Conversion/`  
**Language:** Java  
**Type:** Console  
**Description:** A collection of unit conversions (length, weight, volume, etc.).  
**How to Run:** Compile and run.

---

#### velocity-calculator
**Location:** `velocity-calculator/`  
**Language:** Java / HTML  
**Type:** Web / Console  
**Description:** Calculates velocity given distance and time. May include a simple web frontend.  
**How to Run:** Run the Java file or open the HTML in a browser.

---

### 🔐 Security & Encryption

---

#### Encrypt the Password
**Location:** `Encrypt-the-Password/`  
**Language:** Java  
**Type:** Console  
**Description:** Demonstrates password encryption techniques using Java hashing (MD5/SHA) or custom encryption.  
**How to Run:** `javac *.java && java Main`

---

#### Crypto - Image and Text Encryption Decryption
**Location:** `Crypto-Image and Text Encryption Decryption/`  
**Language:** Java  
**Type:** GUI  
**Description:** Encrypts and decrypts both text strings and image files using cryptographic algorithms. Useful for demonstrating or learning about symmetric encryption.  
**How to Run:** Compile all source files and run the main class.

---

#### Simple Plagiarism Checker
**Location:** `Simple-Plagiarism-Checker-Project/`  
**Language:** Java  
**Type:** Console  
**Description:** Compares two text documents and calculates a similarity score to detect plagiarism.  
**How to Run:** `javac *.java && java Main`

---

#### OTP Generator
**Location:** `OTP generator/`  
**Language:** Java  
**Type:** Console  
**Description:** Generates One Time Passwords (OTPs) for authentication simulations.  
**How to Run:** Compile and run.

---

#### OTP-generator
**Location:** `OTP-generator/`  
**Language:** Java  
**Type:** Console  
**Description:** A single-class OTP generator implementation.  
**How to Run:** Compile and run.

---

#### Password Generator
**Location:** `Password_Generator/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** Generates strong, random passwords based on user-specified length and character types (uppercase, lowercase, digits, symbols).  
**How to Run:** Compile and run the main class.

---

#### RandomPasswordGenerator
**Location:** `RandomPasswordGenerator/`  
**Language:** Java  
**Type:** Console  
**Description:** A simple random password generator.  
**How to Run:** `javac *.java && java Main`

---

### 📚 Algorithms & Data Structures

---

#### Algorithms
**Location:** `Algorithms/`  
**Language:** Java  
**Type:** Console  
**Description:** Collection of classic algorithm implementations for learning and reference.  
**How to Run:** Compile and run individual algorithm files.

---

#### DataStructures
**Location:** `DataStructures/`  
**Language:** Java  
**Type:** Console  
**Description:** Implementations of fundamental data structures — linked lists, stacks, queues, trees, etc.  
**How to Run:** Compile and run.

---

#### Sorting
**Location:** `Sorting/`  
**Language:** Java  
**Type:** Console  
**Description:** Implementations of sorting algorithms: Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, Quick Sort, and more.  
**How to Run:** `javac *.java && java Main`

---

#### Search
**Location:** `Search/`  
**Language:** Java  
**Type:** Console  
**Description:** Search algorithm implementations: Linear Search and Binary Search.  
**How to Run:** Compile and run.

---

#### Fibonacci
**Location:** `Fibonacci/`  
**Language:** Java  
**Type:** Console  
**Description:** Generates the Fibonacci sequence using both iterative and recursive methods.  
**How to Run:** `javac *.java && java Main`

---

#### Lucas Numbers
**Location:** `Lucas Numbers/`  
**Language:** Java  
**Type:** Console  
**Description:** Generates Lucas numbers (similar to Fibonacci but starting with 2, 1).  
**How to Run:** `javac *.java && java Main`

---

#### Tribonacci series
**Location:** `Tribonacci series/`  
**Language:** Java  
**Type:** Console  
**Description:** Generates the Tribonacci series where each number is the sum of the preceding three.  
**How to Run:** Compile and run.

---

#### Patterns
**Location:** `Patterns/`  
**Language:** Java  
**Type:** Console  
**Description:** Generates various star, number, and character patterns (pyramids, diamonds, etc.).  
**How to Run:** `javac *.java && java Main`

---

#### Zeros and One's Pattern
**Location:** `Zeros and One's Pattern/`  
**Language:** Java  
**Type:** Console  
**Description:** Prints patterns made of 0s and 1s.  
**How to Run:** Compile and run.

---

#### Leetcode
**Location:** `Leetcode/`  
**Language:** Java  
**Type:** Console  
**Description:** Solutions to various LeetCode programming challenges.  
**How to Run:** Compile individual solution files.

---

#### Math
**Location:** `Math/`  
**Language:** Java  
**Type:** Console  
**Description:** Mathematical utility functions and demonstrations.  
**How to Run:** Compile and run.

---

#### OrderBook
**Location:** `OrderBook/`  
**Language:** Java  
**Type:** Console  
**Description:** Implements an order book data structure (used in trading/finance) maintaining buy and sell orders sorted by price.  
**How to Run:** Compile and run.

---

#### ListScanner
**Location:** `ListScanner/`  
**Language:** Java  
**Type:** Console  
**Description:** Utility for scanning and processing list data structures.  
**How to Run:** Compile and run.

---

### 🌐 Networking & Backend

---

#### Chat Project
**Location:** `Chat Project/`  
**Language:** Java  
**Type:** Console (TCP Networking)  
**Description:** A client-server chat application using Java Sockets. Multiple clients connect to a server and exchange messages in real time.  
**How to Run:**
```bash
# Start server
javac *.java && java Server

# Start client (in another terminal)
java Client
```

---

#### JAVA SERVER CLIENT NETWORKING (SAME DEVICE)
**Location:** `JAVA SERVER CLIENT NETWORKING(SAME DEVICE)/`  
**Language:** Java  
**Type:** Console (TCP/IP)  
**Description:** Demonstrates Java socket programming for server-client communication on the same machine using localhost.  
**How to Run:** Compile and run the Server, then the Client.

---

#### Quiz Project (Networked)
**Location:** `Quiz project/`  
**Language:** Java  
**Type:** Console (Client-Server)  
**Description:** A networked quiz game where multiple clients connect to a host and answer questions. Supports multiple subjects: General Knowledge, Science, and Programming.  
**Files:**
| File | Purpose |
|------|---------|
| `Host.java` | Server entry point |
| `Client.java` | Client entry point |
| `ClientThread.java` | Handles each client connection |
| `Initiator.java` | Initializes quiz session |
| `question_setter.java` | Loads questions from files |
| `subject_selector.java` | Lets players choose a subject |
| `timer.java` | Per-question timer |
| `General_Knowledge.txt` | GK question bank |
| `Science.txt` | Science question bank |
| `programming.txt` | Programming question bank |

**How to Run:**
```bash
javac *.java
java Host         # Start the server/host
java Client       # Run one or more clients
```

---

#### BlogBackend
**Location:** `BlogBackend-main/`  
**Language:** Java (Spring Boot / Maven)  
**Type:** REST API Backend  
**Description:** A RESTful blog backend API. Supports CRUD operations for blog posts, user management, and authentication.  
**How to Run:**
```bash
mvn spring-boot:run
```

---

#### back-end chat api
**Location:** `back-end--chat-api/`  
**Language:** Java (Spring Boot / Maven)  
**Type:** REST API / WebSocket Backend  
**Description:** A chat application backend built with Spring Boot. Provides REST and possibly WebSocket APIs for a messaging frontend.  
**How to Run:**
```bash
mvn spring-boot:run
```

---

#### maildemo
**Location:** `maildemo/`  
**Language:** Java (Maven)  
**Type:** Backend / Utility  
**Description:** Demonstrates JavaMail API for sending emails programmatically. Useful as a template for email notification features.  
**How to Run:**
```bash
mvn compile
mvn exec:java -Dexec.mainClass="com.example.MailDemo"
```

---

#### Websiteping
**Location:** `Websiteping/`  
**Language:** Java  
**Type:** Utility  
**Description:** Pings a list of websites and reports their availability (up/down) and response time.  
**How to Run:** `javac *.java && java Main`

---

#### the metro app
**Location:** `the_metro_app/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** A metro/subway route planner application. Finds shortest paths between metro stations.  
**How to Run:** Compile and run the main class.

---

### 🐍 Python Projects

---

#### Countdown Timer using Python
**Location:** `Countdown Timer using Python/`  
**Language:** Python  
**Type:** Console  
**Description:** A countdown timer that displays remaining time and triggers an alert when time is up.  
**How to Run:** `python countdown.py`

---

#### DNS Record using Python
**Location:** `DNS Record using Python/`  
**Language:** Python  
**Type:** Console  
**Description:** Queries and displays DNS records for a given domain name using Python's socket or dnspython library.  
**How to Run:** `pip install dnspython && python dns_record.py`

---

#### Face Recognition Using Python
**Location:** `Face Recognition Using Python/`  
**Language:** Python  
**Type:** Console / GUI  
**Description:** Uses OpenCV and face_recognition library to detect and recognize faces from a webcam or image file.  
**Requirements:** `pip install opencv-python face_recognition`  
**How to Run:** `python face_recognition.py`

---

#### Geocoding of a Webpage using Python
**Location:** `Geocoding of a Webpage using Python/`  
**Language:** Python  
**Type:** Script  
**Description:** Extracts address information from a webpage and converts it to geographic coordinates (latitude/longitude).  
**How to Run:** `pip install geopy requests && python geocoding.py`

---

#### Get Current Time
**Location:** `Get Current Time/`  
**Language:** Java / Python  
**Type:** Console  
**Description:** A utility that fetches and displays the current date and time.  
**How to Run:** `javac *.java && java Main` or `python get_time.py`

---

#### Language Translator Using Python
**Location:** `LanguageTranslator-Using-Python/`  
**Language:** Python  
**Type:** Console  
**Description:** Uses Google Translate API (via `googletrans` or `deep_translator`) to translate text between languages.  
**Requirements:** `pip install deep_translator`  
**How to Run:** `python translator.py`

---

#### Screenshot using Python
**Location:** `Screenshot using Python/`  
**Language:** Python  
**Type:** Script  
**Description:** Captures a screenshot of the current screen and saves it as an image file.  
**Requirements:** `pip install pyautogui`  
**How to Run:** `python screenshot.py`

---

#### Duplicate Files Remover
**Location:** `Duplicate files remover/`  
**Language:** Python  
**Type:** Script  
**Description:** Scans a directory for duplicate files (using hash comparison) and removes or lists them.  
**How to Run:** `python duplicate_remover.py`

---

#### Dns_record
**Location:** `Dns_record/`  
**Language:** Python  
**Type:** Console  
**Description:** DNS record lookup utility.  
**How to Run:** `python dns_record.py`

---

#### MEME GENERATOR
**Location:** `MEME GENERATOR/`  
**Language:** Python  
**Type:** Script  
**Description:** Generates memes by overlaying text on images using PIL/Pillow.  
**Requirements:** `pip install Pillow`  
**How to Run:** `python meme_generator.py`

---

### 🌍 Web / JS Projects

---

#### ToDoApp JS
**Location:** `ToDoApp_JS/`  
**Language:** JavaScript / HTML / CSS  
**Type:** Web App  
**Description:** A browser-based To-Do list application with add, complete, and delete functionality. No backend required.  
**How to Run:** Open `index.html` in a web browser.

---

#### stock-algorithm-js-sandbox
**Location:** `stock-algorithm-js-sandbox/`  
**Language:** JavaScript  
**Type:** Console / Web  
**Description:** A JavaScript sandbox for experimenting with stock trading algorithms and strategies.  
**How to Run:** Open in a browser or run with Node.js: `node main.js`

---

#### youtube-playlist-length-cal
**Location:** `youtube-playlist-length-cal/`  
**Language:** JavaScript / HTML  
**Type:** Web App  
**Description:** Calculates the total duration of a YouTube playlist using the YouTube Data API.  
**How to Run:** Open `index.html` in a browser and enter a YouTube playlist URL/ID.

---

#### Data Visualisation
**Location:** `Data Visualisation/`  
**Language:** Java / HTML / JavaScript  
**Type:** Web / Desktop  
**Description:** Generates charts and graphs to visualize data sets. May use Java chart libraries or JavaScript charting libraries.  
**How to Run:** Compile and run the Java file, or open the HTML file in a browser.

---

#### Image Gallery
**Location:** `Image Gallery/`  
**Language:** Java / HTML  
**Type:** Web / Desktop  
**Description:** An image gallery/viewer application that displays images in a grid layout with navigation.  
**How to Run:** Compile and run the Java class, or open the web version in a browser.

---

#### meditation-app
**Location:** `meditation-app/`  
**Language:** HTML / CSS / JavaScript  
**Type:** Web App  
**Description:** A meditation and mindfulness web app with timers, breathing exercises, and calming visuals.  
**How to Run:** Open `index.html` in a browser.

---

### 🛠️ Utility & Miscellaneous

---

#### ASCII Art
**Location:** `Ascii_art/`  
**Language:** Java  
**Type:** Console  
**Description:** Converts images or text into ASCII art representations printed to the console.  
**How to Run:** `javac *.java && java Main`

---

#### Attendance
**Location:** `Attendance/`  
**Language:** Java  
**Type:** Console  
**Description:** A simple attendance tracking system for students or employees.  
**How to Run:** Compile and run.

---

#### Digital Clock
**Location:** `Digital Clock/`  
**Language:** Java  
**Type:** GUI  
**Description:** A real-time digital clock displayed in a Swing window, updating every second.  
**How to Run:** `javac *.java && java Main`

---

#### Email Generator
**Location:** `Email_Generator/`  
**Language:** Java  
**Type:** Console  
**Description:** Generates professional email templates based on user input.  
**How to Run:** Compile and run.

---

#### English Dictionary
**Location:** `Eng_Dictionary/`  
**Language:** Java  
**Type:** Console  
**Description:** A console-based English dictionary — look up word definitions, synonyms, and antonyms.  
**How to Run:** Compile and run.

---

#### Internet Slang's Dictionary
**Location:** `Internet Slang's Dictionary/`  
**Language:** Java  
**Type:** Console  
**Description:** A dictionary of internet slang terms and their meanings.  
**How to Run:** Compile all files and run.

---

#### Convert JPEG to PNG
**Location:** `Convert_JPEG_to_PNG/`  
**Language:** Java  
**Type:** Console  
**Description:** Converts JPEG image files to PNG format using Java ImageIO.  
**How to Run:** `javac *.java && java Main input.jpg output.png`

---

#### SVG File Generator
**Location:** `Svg File Generator/`  
**Language:** Java  
**Type:** Console  
**Description:** Programmatically generates SVG vector graphics files.  
**How to Run:** Compile and run.

---

#### Resume Builder
**Location:** `Resume Builder/`  
**Language:** Java  
**Type:** GUI  
**Description:** A GUI application for building and formatting a professional resume. Users enter personal info, education, and experience, and the app generates a formatted document.  
**How to Run:** Compile and run the main class.

---

#### resume-builder-java
**Location:** `resume-builder-java/`  
**Language:** Java (Maven)  
**Type:** Console / GUI  
**Description:** A Maven-based resume builder with more structured output options.  
**How to Run:**
```bash
mvn compile
mvn exec:java
```

---

#### QuizUp
**Location:** `QuizUp/`  
**Language:** Java  
**Type:** Console  
**Description:** A quiz game with multiple-choice questions across different categories.  
**How to Run:** Compile and run.

---

#### Quotes
**Location:** `Quotes/`  
**Language:** Java  
**Type:** Console  
**Description:** Displays random motivational or famous quotes from a pre-loaded collection.  
**How to Run:** Compile and run.

---

#### Attendance (JavaCodes)
**Location:** `JavaCodes/`  
**Language:** Java  
**Type:** Console  
**Description:** A large collection of standalone Java code snippets covering 200+ Java programming concepts, exercises, and examples.  
**How to Run:** Navigate to the specific file and compile/run it.

---

#### online exam
**Location:** `online exam/`  
**Language:** Java  
**Type:** Console / GUI  
**Description:** An online examination system where students answer multiple-choice questions within a time limit and get scored.  
**How to Run:** Compile and run the main class.

---

#### Add Your Code Hs
**Location:** `Add Your Code Hs/`  
**Language:** Various  
**Type:** Miscellaneous  
**Description:** A placeholder/contribution folder for community code submissions.  

---

#### Utilities
**Location:** `Utilities/`  
**Language:** Java  
**Type:** Console  
**Description:** A collection of general-purpose Java utility methods and helpers.  
**How to Run:** Compile and run.

---

#### cloudscripts
**Location:** `cloudscripts/`  
**Language:** Shell / Scripts  
**Type:** DevOps / Utility  
**Description:** Cloud deployment and automation scripts.  
**How to Run:** Execute the appropriate shell script.

---

## Technologies Used

| Technology | Used In |
|------------|---------|
| **Java SE** (JDK 8+) | Most projects |
| **Java Swing** | GUI game and desktop apps |
| **Java Sockets** | Chat, Quiz networking |
| **Spring Boot** | BlogBackend, Chat API |
| **JavaMail API** | maildemo |
| **Maven** | Brick Breaker, BlogBackend, Chat API, maildemo |
| **MySQL / JDBC** | Medical Store, Fee Management |
| **Servlet / JSP** | Hospital Management |
| **Python 3** | Python utility projects |
| **OpenCV / face_recognition** | Face Recognition |
| **HTML / CSS / JS** | ToDoApp, meditation-app, youtube-cal |
| **Android SDK** | TicTacToe APK, Women Safety App |

---

## Contributing

1. Fork this repository
2. Create a new folder with your project name
3. Add your source files and a `README.md` inside the folder
4. Submit a pull request

**Folder structure for new projects:**
```
Projects/
└── Your Project Name/
    ├── README.md
    ├── Main.java
    └── (other source files)
```

---

> 📌 *This documentation was auto-generated from the project collection. Each project is independently developed and may have varying code quality and styles.*
