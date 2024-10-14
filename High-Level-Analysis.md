# High-Level Context Diagram
![HighLevelContextDiagram](https://github.com/Makendy-Midouin-STAC-Software-Engineer/Fall2024-Tuesday-Team-1/blob/main/wiki/High%20Level%20Context%20Diagram.png)
# User Personas
## Player
Players are the primary and only users of the Number game. There are two players in a game session. They engage in turn-based gameplay, trying to guess each other's chosen 4-digit numbers. Players interact with the game through a console interface, inputting their guesses and receiving feedback. 
# Epics
## Change Game Difficulty
* As a player, I want to be able to select the number of turns each player has per game session to customize the game length.
* As a player, I want to adjust the time allowed for each guess per turn to control the game’s pacing.
## Turn-Based Gameplay
* As a player, I want to receive turn-based prompts for guessing so that the game flows smoothly.
* As a player, I want to input my 4-digit guesses about the opponent’s number to try to win the game.
* As a player, I want immediate feedback on my guesses to know which digits and positions are correct.
* As a player, I want to view a history of all previous guesses and feedback to help me track progress and strategize.
## User Interface
* As a player, I want a simple console interface that provides clear, easy-to-follow text prompts at each stage of the game.
* As a player, I want to see a visible list of all my guesses to reference throughout the game.
* As a player, I want clear turn-based prompts indicating whose turn it is to keep the game running smoothly.
## Feedback System
* As a player, I want immediate feedback after each guess showing which digits are correct and in the correct position so I can refine my next guesses.
* As a player, I want to see a history of all previous guesses to help track progress.
* As a player, I want the option to hide feedback for the first guess to add a layer of challenge.
## Error Handling
* As a player, I want input validation ensuring that my guesses are numeric, exactly 4 digits long, and contain no repeated digits.
* As a player, I want clear error messages for invalid inputs so I can quickly correct any mistakes.
* As a player, I want the game to resume from the last valid state if interrupted so that progress is not lost.
## Game Conclusion
* As a player, I want to receive an immediate notification when I correctly guess the opponent’s number so that I know when the game ends.
* As a player, I want to see a summary of the game statistics at the end, including turns taken and the winner.