## Hangman Game Wiki

### Word API

I created the following tests for `WordAPI`:

![WordAPI tests](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680364728/Screenshot_2023-04-01_165754_nnbtf8.png)
![WordAPI tests](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680364774/Screenshot_2023-04-01_165920_tn4aix.png)
![WordAPI tests](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680364829/Screenshot_2023-04-01_170015_gdxfbc.png)

These tests cover getting words, listing words, and adding/removing words.

### User Authentication

To play Hangman, users need to sign up and sign in. The following methods handle this logic. We want everyone to have an account to be able to display player stats on a leaderboard.

![User authentication methods](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680365017/Screenshot_2023-04-01_170304_idufbn.png)
![User authentication methods](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680365017/Screenshot_2023-04-01_170325_hkde2y.png)

### Game Class

Instead of handling game logic such as correct guesses and moves made in `Word` and `WordAPI`, I decided it would be better to have a `Game` class that gets the info from `Player` and `Word` and handles the playing of the game between itself and `Main`. You can see below the basic structure of `Game` so far:

![Game class structure](https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_500/v1680365294/Screenshot_2023-04-01_170804_coius6.png)

I am still unsure exactly how `Game` will work and whether I need an API to handle games or not.



