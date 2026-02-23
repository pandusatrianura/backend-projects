# Number Guessing Game

## Introduction
Welcome to the Number Guessing Game! This is a simple CLI-based game designed to test your luck and logic. The computer randomly selects a number between 1 and 100, and your goal is to guess it within a limited number of attempts.

## Features
- **Interactive CLI**: Play directly from your terminal.
- **Difficulty Levels**: Choose your challenge:
  - **Easy**: 10 chances
  - **Medium**: 5 chances
  - **Hard**: 3 chances
- **Real-time Feedback**: The game tells you if the target number is greater or less than your guess.
- **Win/Loss Conditions**: Win by guessing correctly or lose by running out of chances.

## How to Play
1. **Start the Game**: Run the application in your terminal.
2. **Select Difficulty**: Choose between Easy, Medium, or Hard.
3. **Make a Guess**: Enter a number between 1 and 100.
4. **Analyze Feedback**:
   - If your guess is incorrect, the game will guide you by stating if the target number is higher or lower.
   - Adjust your strategy based on the feedback.
5. **Win**: Guess the number before your chances run out!

## Sample Output

```plaintext
Welcome to the Number Guessing Game!
I'm thinking of a number between 1 and 100.

Please select the difficulty level:
1. Easy (10 chances)
2. Medium (5 chances)
3. Hard (3 chances)

Enter your choice: 2

Great! You have selected the Medium difficulty level.
Let's start the game!

Enter your guess: 50
Incorrect! The number is less than 50.

Enter your guess: 25
Incorrect! The number is greater than 25.

Enter your guess: 35
Incorrect! The number is less than 35.

Enter your guess: 30
Congratulations! You guessed the correct number in 4 attempts.
```

## Roadmap & Future Improvements
To make the game even more engaging, the following features are planned:
- **Replayability**: Option to play multiple rounds without restarting.
- **Timer**: Challenge yourself to guess as fast as possible.
- **Hint System**: Get clues when you are stuck.
- **High Scores**: Save and display the fewest attempts for each difficulty level.
