# Number Guessing Game 🎯

A simple Python game where the player tries to guess a randomly generated number between 1 and 10.

## Description

The program generates a random secret number and asks the user to guess it. After each guess, the game provides feedback:

- **Too low** if the guess is smaller than the secret number.
- **Too high** if the guess is greater than the secret number.
- **You guessed it!** when the correct number is guessed.

The game continues until the player finds the correct number.

## Code

```python
import random

secret = random.randint(1, 10)

while True:
    guess = int(input("Guess a number between 1 and 10: "))

    if guess == secret:
        print("You guessed it!")
        break
    elif guess < secret:
        print("Too low")
    else:
        print("Too high")
```

## How to Run

1. Install Python 3.
2. Save the code in a file called `guessing_game.py`.
3. Open a terminal or command prompt.
4. Run the program:

```bash
python guessing_game.py
```

## Example

```text
Guess a number between 1 and 10: 5
Too low

Guess a number between 1 and 10: 8
Too high

Guess a number between 1 and 10: 7
You guessed it!
```

## Features

- Random number generation
- Interactive user input
- Unlimited guessing attempts
- Simple game logic using loops and conditions
- Beginner-friendly Python project

## Concepts Used

- Python `random` module
- `while` loops
- Conditional statements (`if`, `elif`, `else`)
- User input with `input()`
- Type conversion using `int()`

## Future Improvements

- Add difficulty levels
- Limit the number of attempts
- Track and display the player's score
- Allow the user to play multiple rounds
- Add hints after several incorrect guesses

## License

This project is open source and free to use.
