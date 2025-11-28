# Design Patterns in the Game System

The game system uses several classic design patterns to ensure modularity, flexibility, and maintainability. The **Observer pattern** is implemented through the `GameObserver` interface, with `ProcessMiningLogger` and `ReportGenerator` as concrete observers. This allows the `Game` class to notify observers about events, such as when a player answers a question, without tightly coupling the game logic to logging or reporting functionality. It is easy to add new observers without modifying the core game.

The **Strategy pattern** is used via the `ScoringStrategy` interface and its implementation in `StandardScoring`. This encapsulates the scoring behavior, allowing different scoring algorithms to be applied interchangeably. The design enables flexible scoring rules and the addition of new strategies without changing the game logic.

The **Factory pattern** is applied with `QuestionLoaderFactory`, which creates specific loaders such as `CsvQuestionLoader`, `JsonQuestionLoader`, and `XmlQuestionLoader`. This pattern hides the creation logic for different types of question loaders and allows the system to be easily extended to support new formats.

The system also uses **composition and aggregation**, with the `Game` class owning `Players` and `Categories`, and each `Category` owning its `Questions`. This models real-world ownership relationships and ensures proper object lifecycle management.

Finally, the **Controller pattern** is implemented in the `GameController`, which mediates between the user interface, the `Game`, the `ScoringStrategy`, and the `QuestionLoader`. This separation ensures that user interaction logic is distinct from core game logic, improving maintainability and clarity.

Overall, these patterns together provide a modular and extensible architecture, promote clear separation of concerns, and make it easier to extend or modify system behavior, such as scoring rules, logging, or question loading, without affecting other components.
