# Changes I have implemented

## `Word`

![](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680636135/1_yew3dd.png)

The first change I have made is to remove the `maxGuesses` variable from word. The reason for this was as I don't think it is necessary for the user to decide how many turns a `word` should have as some players may find certain words harder than another. The main reason for this change however, was to make it easier to implement the `renderMan()` method as I didn't like calculating the mans state based on a percentage of turns left as this meant it would not change on each wrong guess and that is not what users would be familiar with when playing hangman. Each game now has a fixed wrong guess number of 6 and the man will be updated on every wrong guess. 

## `getRandomWord()` in `WordAPI`

![](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680636135/2_lpd1zo.png)

The next change I made was changing the return type of this method to be a `Word` instead of `Word?` the `Word` will not never be null leading to a more null safe program. Instead of returning null the method will now attempt to return a `Word` of a lesser difficulty if the requested difficulty is not present in `WordAPI`.

## `Game Class`

![](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680636136/3_dpznsz.png)

### Game over listener

![](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680692247/game_over_interface_sazvxm.png)

The `GameOverListener` is an interface used in the Hangman game to notify other parts of the program when the game is over. It contains a single method called `onGameOver()` which can be implemented by other classes that need to respond to the game ending. 

![](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680692256/setting_game_over_listner_rhw4ky.png)
![](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680692474/game_over_interface_leurk6.png)

In the Hangman game, the `Game` class checks if a `GameOverListener` has been set using the `setGameOverListener(listener: GameOverListener)` method. If a listener is set, when the game ends, the `Game` class calls the `onGameOver()` method of the listener, notifying it that the game is over. 

One example of a class that can implements the `GameOverListener` interface is the `Main` class, which can display a message to the player when the game is over. By setting itself as the `GameOverListener` using the `setGameOverListener()` method of the `Game` class, the `Main` class can receive the game over notification and display the message to the player. In the future I may use this listener in another class such as `PlayersAPI` to save all the updated data such as high scores when the game ends.

## What's next?

Moving forward, there are a few things I plan to work on for this project. First, I want to create more tests for the Game class to ensure that it is functioning as intended and to catch any bugs or issues that may arise. This will involve testing different scenarios such as correct and incorrect guesses, as well as testing different difficulty levels to ensure that they are working properly.

In addition, I plan to include Jacoco in my project. Jacoco is a code coverage tool that helps ensure that all code paths are being executed during testing. By using Jacoco, I can get a better understanding of how much of my code is being tested and where I may need to focus my testing efforts. To use Jacoco in my project, I will need to add the Jacoco plugin and dependencies to my project build file and run my tests with Jacoco enabled.

By creating more tests for the Game class and using Jacoco to measure code coverage, I can improve the quality and reliability of my Hangman game project.

