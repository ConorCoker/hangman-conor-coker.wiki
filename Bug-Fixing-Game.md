# Bug fixing `Game`

To begin bug fixing our `makeGuess()` method not working for duplicate letters in words, I began writing tests for `Game` to make it easier to test whether my changes worked or not. I have written the following tests so far.

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_400/v1680633337/2_l4srk1.png">
<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_400/v1680633337/3_hicujq.png">

Through testing, I learned that the issue was with this code below.

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_400/v1680633337/bug_rr5ohy.png">

The bug was occurring because we were using the original `word` to get the index of where we should place the correctly guessed letter. For example, let's take the `word` "hello". In our game, "hello" would first be displayed as "[_,_,_,_,_]" if the user was to guess a "h" and an "l", it would look like "[h,_,l,_,_]", if the user was to guess another "l", the code would search for an "l" in the `word`, but the first appearance of "l" would be overwritten again as an "l". So in other words, it was impossible for any other "l" to be unhidden.

## The solution

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_400/v1680633945/4_fu8hgy.png">

When a correct guess happens, we now check the `underscores` `array` to check if any `Char` matches our guess (this means the letter was already guessed). A for loop then activates starting at the first occurrence of the letter in the `underscores` `array`. We use the variable `i` from the for loop to iterate through the original word checking does the guess match any other letter and if so is that index in the `underscores` `array` still hidden by a _ if so we update that index in the `underscores` to be that letter.

This fixed the issue, as you can see in the tests that we have checked up to 4 repeating letters.
