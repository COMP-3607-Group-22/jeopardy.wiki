# Introduction
## Team (NAME - ID - GITHUB NAME)
Charak Ali - 816036028 - ViokerGH  
Keyonn Browne - 816039940 - lifexpert0-beep  
Kieron Seepersad - 816041436 - kieron-s

## Project Scope

This project develops a Java-based Multi-Player Jeopardy Game for 1–4 players on a single device. Players load game content from CSV, JSON, or XML files, select categories and question values, answer questions, and track scores while the system prevents repeated questions. All interactions are logged in a structured CSV for process mining, and a detailed summary report of gameplay is generated. The project demonstrates Object-Oriented Design, SOLID principles, design pattern implementation, automated testing, and professional documentation.

# Design
## Design Patterns Justification
For this project, we thought that Adapter, Command and Builder would be appropriate to get the task done as each solved a specific problem that would be encountered while building the system.

- Adapter Design Pattern was utilized to standardize how questions are loaded from different file formats, this allows the system to treat all parsers       equally without changing the core logic of the program.
- Builder Design Pattern was chosen to simplify the creation of questions and categories, this made the initialization process easier to navigate and reduced the complexity of making those objects.
- Command Design Pattern was chosen as it was ideal for it's logging capabilities and it allowed us to model game actions such as selecting player count, answering questions etc. This modeling helped us decouple actions and make our code maintainable and flexible due to the modularity that the design pattern introduces.

## SOLID application
Our Multi-Player Jeopardy Game was designed to follow all five SOLID principles to ensure maintainability, flexibility, and ease of extension. Below are some examples of us maintaining SOLID but it is not just limited to these examples. <br>

### Single Responsibility Principle (SRP) <br>
- The FileParser hierarchy only handles file reading/parsing 
- Game Engine manages the turn based gameplay logic 
- Event Logger writes process-mining formatted log entries  
 <br>This separation prevents classes from becoming overly complex and makes each component easier to test and modify.
### Open/Closed Principle (OCP)

- The FileParser interface allows adding new file formats (e.g., YAMLParser) without modifying existing parsers.
- New question types or scoring rules can be introduced by subclassing or injecting new strategies. <br>
<br>This allows future expansion without breaking working functionality.
### Liskov Substitution Principle (LSP) <br>
- All parsers inherit from FileParser, and the GameEngine does not need to know which specific parser is being used.
- Player objects can be handled uniformly regardless of internal differences. <br>
<br>This ensures components remain interchangeable and consistent.
### Interface Segregation Principle (ISP) <br> 
-  FileParser defines only one responsibility: parse()
-  Logger provides only logEvent() <br>
<br>Classes do not depend on methods they do not use, reducing bloat and making components easier to implement and mock for testing.
### Dependency Inversion Principle (DIP) <br>
- The GameEngine depends on FileParser, not CSVParser/JSONParser/XMLParser.
- GameEngine depends on the Logger interface, not the EventLogger implementation. <br>
<br> This makes the system more flexible, testable, and resilient to change.
# Class Diagram
<img width="1981" height="1719" alt="COMP3607 Project Class Diagram drawio" src="https://github.com/user-attachments/assets/b89519e3-4814-4e44-bd04-16db4bc9cd72" />

# Implementation
## Instructions
1. To start the game, run the main function.
2. Enter the name of the file that contains the game data, this should be located in the resources folder.
3. Input how many players will be playing the game.
4. Enter the names of the players playing the game.
<br> * Player 1's Turn Starts * <br>
5. Select a category from the ones posted in the command interface.
6. Select a question from by selecting the dollar values posted.
7. Answer the question utilizing A,B,C,D.
<br> * Player Turn Iterates * <br>
8. Repeat Steps 5-7 until all categories are exhausted.
9. Game Terminates and Generates an Event Log and a Game Report file that can be found in resources. 
## File Format Details
### **Game Data CSV Format**
Category,Value,Question,OptionA,OptionB,OptionC,OptionD,CorrectAnswer
### **Game Data JSON Format**
{
        "Category": "Category", <br>
        "Value": integer, <br>
        "Question": "Question", <br>
        "Options": { <br>
            "A": "Option A", <br>
            "B": "Option B", <br> 
            "C": "Option C", <br>
            "D": "Option D" <br>
        }, <br>
        "CorrectAnswer": "A" <br>
    }
### **Game Data XML Format**
```<JeopardyQuestions> 
<QuestionItem> 
<Category>Category</Category> 
<Value>Value</Value> 
<QuestionText>Question Text</QuestionText> 
<Options> 
<OptionA>int num;</OptionA> 
<OptionB>float num;</OptionB> 
<OptionC>num int;</OptionC> 
<OptionD>integer num;</OptionD> 
</Options> 
<CorrectAnswer>A</CorrectAnswer> 
</QuestionItem> 
<JeopardyQuestions> 
```
### Event Log (CSV) <br>
Case_ID,Player_ID,Activity,Timestamp,Category,Question_Value,Answer_Given,Result,Score_After_Play
### Game Report
Case ID, Players, Gameplay Summary (Turn, Question , Answer, Score after turn) , Final Score
# Test Summary
## Test Suite

- `CSVParserAdapteeTest` — 3 tests (CSV parsing + missing files)  
- `JSONParserAdapteeTest` — 3 tests (JSON parsing + missing files)  
- `XMLParserAdapteeTest` — 3 tests (XML parsing + missing files)  
- `GameplayTest` — 7 tests (turn rotation, question & category removal, game end)  
- `ScoringTest` — 4 tests (correct/wrong answers, scoring)  
- `ReportGenerationTest` — 2 tests (report content and final scores)  
- `EventLoggingTest` — 3 tests (event log format and data)  
                                     
**Total Tests** : 27

## Results

<img width="949" height="600" alt="image" src="https://github.com/user-attachments/assets/ff0aac59-94bb-4709-b170-f095752ea546" />
<img width="905" height="447" alt="image" src="https://github.com/user-attachments/assets/0f5906b8-d845-4da9-8f2d-14391d1b8c6b" />
<img width="655" height="199" alt="image" src="https://github.com/user-attachments/assets/9c57826d-7401-4885-a0e3-0334bf08b0f6" />


# Demo Video Link
https://youtu.be/_Y9IS0mJNAs