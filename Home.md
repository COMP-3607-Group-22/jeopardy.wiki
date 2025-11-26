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
## File Format Details

# Test Summary
## Test Suite
## Results

# Demo Video Link
https://youtu.be/_Y9IS0mJNAs