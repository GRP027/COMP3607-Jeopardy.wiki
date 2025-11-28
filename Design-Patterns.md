# Design Patterns in the Game System

The game system uses several classic design patterns to ensure modularity, flexibility, and maintainability. 

The program uses **four distinct patterns** that will be highlighted in this section of the wiki.

## The Observer Pattern
The **Observer pattern** is implemented through the `GameObserver` interface, with `ProcessMiningLogger` and `ReportGenerator` as concrete observers. This allows the `Game` class to notify observers about events, such as when a player answers a question, without tightly coupling the game logic to logging or reporting functionality. It is easy to add new observers without modifying the core game.

## The Strategy Pattern
The **Strategy pattern** is used via the `ScoringStrategy` interface and its implementation in `StandardScoring`. This encapsulates the scoring behavior, allowing different scoring algorithms to be applied interchangeably. The design enables flexible scoring rules and the addition of new strategies without changing the game logic.

## The Factory Pattern
The **Factory pattern** is applied with `QuestionLoaderFactory`, which creates specific loaders such as `CsvQuestionLoader`, `JsonQuestionLoader`, and `XmlQuestionLoader`. This pattern hides the creation logic for different types of question loaders and allows the system to be easily extended to support new formats.

## The Controller Pattern
Finally, the **Controller pattern** is implemented in the `GameController`, which mediates between the user interface, the `Game`, the `ScoringStrategy`, and the `QuestionLoader`. This separation ensures that user interaction logic is distinct from core game logic, improving maintainability and clarity.

Overall, the combination of these four patterns create a functional program that adheres to SOLID Principles. These patterns together provide a modular and extensible architecture, promote clear separation of concerns, and make it easier to extend or modify system behavior, such as scoring rules, logging, or question loading, without affecting other components. That leads us to segue into the next section of this Wiki. 

<p align="center">⬇️</p>



***


# Compliance with SOLID Principles

The Jeopardy game was designed with a strong focus on **object-oriented principles**, particularly the SOLID design principles, to ensure maintainability, extensibility, and clarity in code structure. Each principle was carefully applied as follows:

## Single Responsibility Principle (SRP)

Each class in the system has a clearly defined responsibility. The `Game` class manages the overall gameplay and game state, `Player` manages individual player data and scoring, loader classes handle the import of questions from different formats (CSV, JSON, XML), and `ReportGenerator` focuses solely on generating game reports. This separation ensures that changes in one area of the system have minimal impact on others.

## Open-Closed Principle (OCP)

The system is designed to be open for extension but closed for modification. For example, new question loaders or scoring strategies can be added without altering the existing game logic. By depending on interfaces like `QuestionLoader` and `ScoringStrategy`, the system can grow with new functionality while keeping the core classes intact.

## Liskov Substitution Principle (LSP)

All class implementations are designed to be replaceable with their interfaces or parent types without altering program correctness. A new loader implementing `QuestionLoader` or a new scoring strategy implementing `ScoringStrategy` can be used interchangeably in the game without requiring changes to the `GameController` or `Game` classes.

## Interface Segregation Principle (ISP)

Interfaces are kept quite simple, ensuring that classes only implement the interfaces that provide relevant functionality. For example, the class, `GameObserver` has only the `update` method, and `Loaders` only need the `loadQuestions` method, preventing unnecessary implementation burdens.

## Dependency Inversion Principle (DIP)

High-level modules, such as `GameController`, depend on abstractions rather than concrete implementations. This allows the system to remain modular and flexible, enabling easy swapping of scoring strategies, question loaders, or observers without touching the high-level game logic.

---

