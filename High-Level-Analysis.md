
![Highhlvl](https://github.com/user-attachments/assets/c75be5e4-e7cd-4199-8a32-ecd86d66cf4e)
# High-Level Context Diagram
# User Personas
## Player
Players are the primary and only users of the Number game. There are two players in a game session. They engage in turn-based gameplay, trying to guess each other's chosen 4-digit numbers. Players interact with the game through a console interface, inputting their guesses and receiving feedback. 
# Epics
## Game Setup
* Start a new game session to begin playing with another player.
* Input player names at the start for personalized game addressing.
* Choose and securely input a 4-digit number for the opponent to guess.
* Restrict the "chosen" input number to have no repetitive numbers.
## Gameplay Mechanics
* Receive prompts for turn-based guessing.
* Input 4-digit guesses about the opponents number.
* Get immediate feedback on guesses, including correct digits and positions.
* View a history of previous guesses and feedback to track progress.
* Implement input validation to maintain game integrity (e.g.,prevent non-numeric or incorrect length inputs).
## Game Conclusion
* Receive immediate notification upon correctly guessing the opponent's number.