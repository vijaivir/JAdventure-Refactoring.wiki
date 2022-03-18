## Introduction

Our initial [project](https://github.com/realjaidhaliwal/game-of-life-modern-java) for Milestone 1 was comparatively small and we were unable to recognize sufficient code smells and refactoring opportunities. After exploring several projects, we decided to work on JAdventure, a text-based Role Playing Game (RPG) written in Java. We chose this project as we were able to identify a variety of code smells and it had a greater unit test coverage.  

## Code Smells
The IntelliJ Deodorant plugin ***(_any other methods?_)*** was used to identify the following code smells:

1. Bloaters: Long methods, large classes, long parameter lists, or not creating small classes for small objects cause the code to "bloat." This is the most common code smell as developers build on top of their existing code and add new functionality, adding complexity to the code and making it difficult for another person to understand the code. Bloaters can be refactored by extracting some functionality or redundant code into a new method.

2. Couplers: Feature envy, message chain, and middleman classes are some examples of couplers. The code smell we identified was Feature Envy which occurs when a method accesses data from another object more than its own data. It can be corrected by moving a method into a more appropriate class or extracting the method by splitting it into more relevant classes. 

## Testing Code

## Refactoring

### Refactoring 1: 

## Team work log 
| Member(s) | Task                                                               | Time Spent |
| --------- | ------------------------------------------------------------------ | ---------- |
| Owen      | Reorganized wiki for Milestone 2                                   | 10 mins    |
| Owen      | Setup workflow to run tests                                        | 20 mins    |
| Owen      | Refactored feature envy code smells and updated test coverage      | 6 hrs      |
| Karen     |                                                                    |            |
| Owen      | Reviewed Long Method in Entity Class PR                            | 15 mins    |
| Jai       | Code smell analysis and refactored long methods                    | 1 hr       |
| Jai       | Drafted Wiki Introduction and Code Smells section                  | 30 mins    |
| Owen      | Reviewed Jai's Refactoring Long Methods PR                         | 20 mins    |