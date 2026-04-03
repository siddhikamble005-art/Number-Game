🎮 Number Guessing Game (Java)

📌 Project Overview

This is a simple and interactive **Number Guessing Game** developed in Java.
The program generates a random number between 1 and 100, and the player must guess it within a limited number of attempts.

The game provides feedback after each guess and includes a scoring system along with multiple rounds.

🚀 Features

* 🎲 Random number generation (1 to 100)
* ⌨️ User input for guessing
* 📊 Feedback on guesses:

  * Too high
  * Too low
  * Correct
* 🔁 Multiple rounds (play again option)
* ⏳ Limited number of attempts
* 🏆 Score calculation based on performance

🛠️ Technologies Used

* Java
* Scanner (for user input)
* Random class (for number generation)

 🎯 How the Game Works

1. The system generates a random number between 1 and 100.
2. The player is given a limited number of attempts (e.g., 5).
3. After each guess:

   * The program tells if the guess is too high or too low.
4. If the player guesses correctly:

   * Points are awarded based on remaining attempts.
5. If the player runs out of attempts:

   * The correct number is displayed.
6. The player can choose to play again.
7. Total score is displayed at the end of each round.

🧮 Scoring System

Score is calculated using the formula:

Score = (Max Attempts - Attempts Used + 1) × 10

* Fewer attempts = Higher score
* More attempts = Lower score

▶️ How to Run the Project

1. Clone the repository:

   ```bash
   git clone https://github.com/your-username/number-guessing-game.git
   ```

2. Navigate to the project folder:

   ```bash
   cd number-guessing-game
   ```

3. Compile the program:

   ```bash
   javac NumberGame.java
   ```

4. Run the program:

   ```bash
   java NumberGame
   ```
📷 Sample Output

```
Welcome to the Number Guessing Game!
Guess a number between 1 and 100
You have 5 attempts.

Enter your guess: 50
Too low!

Enter your guess: 75
Too high!

Enter your guess: 63
Correct! You guessed the number!
You earned 30 points.

📌 Future Improvements

* Add difficulty levels (Easy/Medium/Hard)
* Add graphical user interface (GUI)
* Store high scores
* Add timer-based challenges



