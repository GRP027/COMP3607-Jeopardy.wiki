
# Use of AI Support
AI was used to design diagrams, refactor code, write documentation, and clarify system functionality. All outputs were reviewed, validated, and adjusted by the team to ensure correctness and accuracy.

## AI Tools Used:
* ChatGPT
* Qwen.ai
* Mermaid.js.org (Diagrams)
* PlantUML (Diagrams)

# AI Implementation for Jeopardy Game

This table documents all AI interactions specifically related to the Jeopardy game, showing the **date used**, **group member**, **prompt summary**, **code or content generated**, and **purpose**.



| Date Used   | Group Member | Prompt Summary | Code / Content Generated | Purpose |
|------------|--------------|----------------|-------------------------|---------|
| 2025-10-15 | Reshon Nelson | <div>Design a Java class structure for a multiplayer Jeopardy <br> game that supports 1–4 players, turn-based gameplay, <br> and prevents reuse of answered questions. </div> | `GameEngine.java`, `Player.java`, `Question.java`,`GameBoard.java` skeleton with core logic and encapsulation | <div>To establish a foundational OOP model <br> and to ensure that the SOLID principles were adhered to.</div> |
| 2025-10-18 | Reshon Nelson | <div>Implement a Process Mining event logger in Java that writes <br> to `game_event_log.csv` with columns: `Case_ID,Player_ID,Activity,Timestamp,Category,Question_Value, Answer_Given,Result,Score_After_Play` — matching the sample format exactly. </div> | an example of `EventLogger.java` with ISO timestamps and singleton observer, `onSystemEvent` / `onEvent` methods | <div>To understand the logging logic needed for the code. <br></div> |
| 2025-10-22 | Reshon Nelson | <div>Create three Java parsers (CSV, JSON, XML) for Jeopardy <br> questions using the Strategy pattern. Input format must match <br> `sample_game_XML.xml`. </div> | `QuestionParser.java` interface + <br> `CsvQuestionParser.java`, `JsonQuestionParser.java`, <br> `XmlQuestionParser.java` (These were later implemented as "Question Loaders") | <div>This prompt was used in early development to have an outline of Loaders/Parsers <br> that support all 3 file formats.</div> |
| 2025-10-25 | Reshon Nelson | <div>Generate a TXT report generator in Java that outputs a <br> summary matching `sample_game_report.txt` exactly, including <br> Case ID, players, turn-by-turn, and final scores. </div> | `TxtReportGenerator.java` producing headers, <br> turn-by-turn log, final scores with exact spacing and formatting | <div>To ensure the report matches given sample, <br> so the app can function as intended. </div> |
| 2025-10-28 | Reshon Nelson | <div>Refactor the game to use Observer and Command patterns: <br> log events on question selection/answer, and encapsulate <br> gameplay actions. </div> | `GameObserver.java`, integration of `EventLogger` as observer; <br> `AnswerCommand.java` implementing `GameCommand` | <div>To apply **Observer & Command patterns** <br> and to separate logging from core logic. </div> |
| 2025-11-02 | Reshon Nelson | <div>Write some JUnit 5 tests for: (1) XML parsing of <br> `sample_game_XML.xml`, (2) scoring logic (correct/incorrect), <br> (3) event logging</div> | `GameEngineTest.java` with `@TestMethodOrder`, <br> assertions on score delta, file output validation | <div>Achieve comprehensive test coverage <br> through diagnoses from AI tools.</div> |
| 2025-11-24 | Reshon Nelson | <div>Show a PlantUML class diagram for the Jeopardy game</div> | Full UML class diagram including Game, Player, Category, Question, Controllers, Scoring, Loaders, and Observers. **(Please note that the Class Diagram was heavily revised for functionality and multiplicities after this prompt)** | <div>To create a complete system overview for <br> design and wiki documentation.</div> |
| 2025-11-25 | Reshon Nelson | <div>Explain CsvQuestionLoader limits and CSV types supported</div> | Text explanation of how many questions can be loaded and CSV requirements | <div>To clarify question loading functionality <br> and file format constraints.</div> |
| 2025-11-26 | Reshon Nelson | <div>Refactor GameController to cleanly handle scoring and question loading</div> | Refactored Java code for GameController with improved structure | <div>To improve code readability, <br> maintainability, and modularity.</div> |
| 2025-11-27 | Reshon Nelson | <div>Explain design patterns used in the Jeopardy game and create a wiki-ready summary</div> | Text summary describing Observer, Strategy, Factory, Composition, and Controller patterns | <div>To gain inspiration for what the Wiki should look like in theory. <br> (I have never dealt with GitHub Wiki. This provided short, readable and emoji heavy text that was an outline of what I wanted the wiki to look like. Minus the emojis, and the cold, cybernetic machine-learning, I got what I was looking for.)</div> |
| 2025-11-27 | Reshon Nelson | <div>Format this info for GitHub wiki Markdown</div> | Formatted Markdown content ready to insert into wiki | <div>This is to explore better formatting options to declutter pages <br> and make them more appealing to Miss Ragbir and Mr. Rasheed. <br> This was also to take sentences and paragraphs from Word, that did not translate well into GitHub Wiki's Markdown language. It's like going from coding in Python to machine assembly. <br> (Proof that this Wiki was edited by human hands)</div> |

***

| Date Used   | Group Member | Prompt Summary | Code / Content Generated | Purpose |
|------------|--------------|----------------|-------------------------|---------|
| 2025-11-19, 09:10 | Aaron Payne | Create a Maven Java project for a Jeopardy-style game with standard folder structure, class definitions, package declarations, and comments describing intended functionality. Include folder tree, JUnit in pom.xml, and instructions to run Maven project. | Maven project skeleton with packages and empty class definitions, pom.xml with JUnit dependency, folder tree layout | To establish the project structure and setup unit testing framework for development |
| 2025-11-19, 15:40 | Aaron Payne | Expand Player and Question classes with real attributes and include unit tests. | Updated Player and Question classes with attributes, input validation, immutable Question class, JUnit test classes for Player | To create fully functional model classes and ensure correctness through unit testing |
| 2025-11-20, 10:20 | Aaron Payne | Create Category and GameModel classes with example usage. | Category and GameModel class code, methods to find category by name, UML diagram for classes | To implement core game structure and provide visual documentation of relationships |
| 2025-11-20, 16:05 | Aaron Payne | Implement CSV loader for format: Category,Value,Question,OptionA–D,CorrectAnswer. | CsvQuestionLoader class, CSV parsing logic, handling malformed rows, unit tests | To load questions from CSV files reliably and prepare for future JSON loader extension |
| 2025-11-21, 08:25 | Aaron Payne | Implement GameController and Strategy Pattern for answer checking. | GameController class code integrating ScoringStrategy, answer evaluation methods, sequence diagrams | To separate control logic from game model and support multiple scoring strategies |
| 2025-11-21, 15:55 | Aaron Payne | Implement thread-safe Singleton EventLogger writing to log file. | EventLogger class with singleton pattern, thread-safety, daily rolling logs, log level management | To ensure safe and centralized logging of game events during execution |
| 2025-11-22, 09:00 | Aaron Payne | Create ReportGenerator to output scores and stats to text file. | ReportGenerator class code generating text and JSON reports, ASCII formatting | To track game outcomes and generate player statistics for analysis |
| 2025-11-22, 16:40 | Aaron Payne | Create Swing GUI mockup with header, categories, 5×5 grid. | Swing GUI mockup code with placeholders and layout components | To visualize the game interface and test responsiveness before backend integration |
| 2025-11-23, 09:15 | Aaron Payne | Connect GUI to backend, show questions, disable buttons, update score. | Integrated GUI code displaying questions, greyed-out buttons, score updates, animations | To connect frontend to game logic and enable interactive gameplay |
| 2025-11-23, 12:40 | Aaron Payne | Refactor using Observer pattern for automatic GUI updates. | Refactored Game and GUI code using PropertyChangeListeners, UML diagrams | To implement automatic GUI updates on game state changes and improve maintainability |
| 2025-11-23, 15:15 | Aaron Payne | Create multiple-choice Swing dialog for question answering. | Swing dialog code for multiple-choice questions with keyboard shortcuts, enforced selection, optional media support | To improve user interaction and allow seamless question answering experience |
| 2025-11-23, 18:00 | Aaron Payne | Finalize project: refactor, full unit tests, GitHub Wiki, UML, README. | Full project code, unit test stubs, wiki content, UML diagrams, README file | To complete the project and prepare documentation and release materials |


***


| Date Used | Group Member | Prompt Summary | Code / Content Generated | Purpose |
|-----------|--------------|----------------|-------------------------|---------|
| 2025-11-27 | Calliste Charles | Initial request to start the Jeopardy game project concisely | High-level guidance and suggested starting points | To establish a clear project starting plan for the game |
| 2025-11-27 | Calliste Charles | Request for help with design patterns | Explanation and examples of Observer, Strategy, and Factory patterns | To incorporate appropriate design patterns into the game architecture |
| 2025-11-27 | Calliste Charles | Ask for the next development step | Detailed instructions for stepwise implementation | To guide the project flow logically |
| 2025-11-27 | Calliste Charles | Provide code for these steps | Skeleton and implementation code snippets for Game, Player, Category, Question | To generate the basic code structure for the game |
| 2025-11-27 | Calliste Charles | Import errors, class not recognized | Troubleshooting advice for project setup and imports | To resolve environment/project setup issues |
| 2025-11-27 | Calliste Charles | Is folder upload possible? | Guidance on project file organization and sharing | To clarify workflow for including all project files |
| 2025-11-27 | Calliste Charles | Add features to Game class for Jeopardy | List of required attributes, methods, and relationships for Jeopardy gameplay | To adapt the Game class for proper Jeopardy functionality |
| 2025-11-27 | Calliste Charles | Full Game class code with all changes | Complete `Game.java` with players, categories, observers, scoring, and methods | To provide ready-to-use Game class implementation |
| 2025-11-27 | Calliste Charles | Full code for scoring classes | `ScoringStrategy.java` and `StandardScoring.java` with evaluateAnswer logic | To implement flexible scoring mechanism for the game |
| 2025-11-27 | Calliste Charles | ReportGenerator implementation | Complete `ReportGenerator.java` with logging, observer update, and report generation | To handle game reporting and observer notifications |
| 2025-11-27 | Calliste Charles | Generate record of this chat with timestamps | Timestamped log of all prompts and responses | To provide documentation and AI usage tracking for the project |
| 2025-11-27 | Calliste Charles | Request to create DataLoader class | High-level design for `DataLoader`, suggested patterns, structure | To initialize the game with a structured loader component |
| 2025-11-27 | Calliste Charles | Implementation for QuestionLoaderFactory | Full `QuestionLoaderFactory.java` using Factory Method, format detection | To provide extensible loader creation logic |
| 2025-11-27 | Calliste Charles | CSV Question Loader | Full `CsvQuestionLoader.java` with OpenCSV, validation, test examples | To load questions from CSV files with proper validation |
| 2025-11-27 | Calliste Charles | Other loaders | `JsonQuestionLoader.java` and `XmlQuestionLoader.java` with Jackson, validation | To provide complete question-loading support for multiple formats |
| 2025-11-27 | Calliste Charles | Request for chat record with timestamps | Generated full timestamped interaction log | To document all prompts for project history and AI usage reporting |

