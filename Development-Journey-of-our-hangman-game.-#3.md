### WordAPI Implementation

Before creating our menu for the game, I needed to work on `WordAPI` to implement the functionality for getting a word and displaying it to the user as underscores to represent the unknown letters.

![Screenshot of methods for getting a word by index or random word](https://res.cloudinary.com/dapwn0cxa/image/upload/v1680280009/Screenshot_2023-03-31_171950_aayjov.png)

![Screenshot of our `gameWord` value and our char array for the letters of the word and another arraylist for the underscores representing the word.](https://res.cloudinary.com/dapwn0cxa/image/upload/v1680280009/Screenshot_2023-03-31_171910_ssyelz.png)

You can see that our game word is stored, and a char array is created from the word. A char arraylist of underscores is created with an underscore for each letter of the `gameWord`. An arraylist was used here as we will need to update it when a user guesses a correct letter.

![Screenshot of setting up char arrays](https://res.cloudinary.com/dapwn0cxa/image/upload/v1680280009/Screenshot_2023-03-31_172021_exstud.png)

### Main Class

I then worked on the main class and set up our menu to gain a better understanding of what I need to implement in the app.

![Screenshot of menu for game](https://res.cloudinary.com/dapwn0cxa/image/upload/v1680280009/Screenshot_2023-03-31_172055_lmxrds.png)

### Dokka Integration

Finally, I updated my Gradle files to include Dokka in my project.

![Screenshot of implementing Dokka in my project's build.gradle](https://res.cloudinary.com/dapwn0cxa/image/upload/v1680280009/Screenshot_2023-03-31_153106_maueng.png)

Next, I need to write testing methods for these new implementations.
