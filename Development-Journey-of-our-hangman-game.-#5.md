# `Game` class

The `Game` class is responsible for handling the logic of the game, such as handling guesses and updating the hangman UI accordingly, leaving the `WordAPI` and `PlayerAPI` classes to handle only words and players, respectively.

![](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680546917/1_wesczf.png)

A `Game` object is created with one parameter of type `Word`, which represents the word being played. The `Game` class has the following global variables:

1. `turnsLeft`: This is set to the `Word`'s maximum number of guesses. It controls how long the game will last and is reduced by one on each wrong guess.
2. `underscores`: This is an `ArrayList` of `Char`, which is filled with underscores representing the hidden word. This happens in the `init` block where `setup()` is called.
3. `gameOver`: This is a `boolean` that is set to `false` until the `Word` is guessed or `turnsLeft` reaches 0.

<div>
    <img src="https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_300/v1680546917/2_sld4sr.png" alt="Hangman Example 2" style="display: inline-block;">
    <img src="https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_300/v1680546917/3_o85uaq.png" alt="Hangman Example 3" style="display: inline-block;">
</div>

## Handling the UI
![](https://res.cloudinary.com/dapwn0cxa/image/upload/v1680549340/5_t4odo3.png)

The `printGameScreen()` method handles printing the `underscores` and rendering the hangman to the screen using the `renderMan()` method. The `renderMan()` method gets a percentage of guesses left to display what state our hangman is in. For example, if we have used 25% of our guesses, only the rope and head will be displayed, but when we have used 75%, then the man's entire body except one leg will be displayed, indicating how many guesses there are left before game over. The reason for doing it this way was that each `Word` has a different number of `maxGuesses`, so doing a percentage of guesses left was the only way I could think to implement this feature. If each `Game`/`Word` had a fixed number of guesses, it would have been easier to implement and update it on each wrong answer.

## Handling guesses
The `makeGuess(guess:Char,player:Player)` handles the logic for guessing. This will be called from main with the `guess` and the `Player` who made the guess sent in as parameters. It first checks to see is there any `turnsLeft` and if so it sees does the `gameWord` contain that letter. If it does contain the letter the `Players` `score` is updated and the `underscores` `ArrayList` is updated to reveal that letter. If the guess is wrong the `Games` `turnsLeft` is reduced by one. If the method is called when `turnsLeft` is 0 it will set `gameOver` to true indicating that the game is finished.

### Work that still needs to be done
There is currently a bug that if a letter has two or more identical letters such as "L" in "hello" it will only allow the user to guess "L" once.
I also need to write tests for `Game`. 
I am also unsure as to whether I need to write an `GameAPI` class however I don't think I do due to only one game existing as any one time in the system.


