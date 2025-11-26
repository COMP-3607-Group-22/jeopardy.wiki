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

# Class Diagram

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
```<JeopardyQuestions> <br>
<QuestionItem> <br>
<Category>Category</Category> <br>
<Value>Value</Value> <br> 
<QuestionText>Question Text</QuestionText> <br>
<Options> <br>
<OptionA>int num;</OptionA> <br>
<OptionB>float num;</OptionB> <br>
<OptionC>num int;</OptionC> <br>
<OptionD>integer num;</OptionD> <br>
</Options> <br>
<CorrectAnswer>A</CorrectAnswer> <br>
</QuestionItem> <br> 
<JeopardyQuestions> <br> 
```
### Event Log (CSV) <br>
Case_ID,Player_ID,Activity,Timestamp,Category,Question_Value,Answer_Given,Result,Score_After_Play
### Game Report
Case ID, Players, Gameplay Summary (Turn, Question , Answer, Score after turn) , Final Score
# Test Summary
## Test Suite
## Results

# Demo Video Link
https://youtu.be/_Y9IS0mJNAs