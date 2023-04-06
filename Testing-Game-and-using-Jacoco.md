## Testing `Game`

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_300/v1680801692/1_fvvvxr.png" width="200">
<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_300/v1680801692/2_r4aqrr.png" width="200">

Above are two examples of methods I have written for `GameTest`. They are testing the tracking of guesses and updating stats post-game. If you look closely, you will notice that in some of the tests when guessing, we are sending in capital letters. This is important to test as originally sending in a capital would cause an `ArrayOutOfBoundsException` due to using `underscores.indexOf(guess)` in our for loop. `indexOf` is case-sensitive, so it would return -1 if the letter was the opposite case of what was in the `Gameword`. I wrote these two `Util` methods to solve this issue.

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/c_scale,w_300/v1680802121/3_mrk3wj.png" width="200">

Our `Game` class is finally working well. It is now time to move onto some testing methods and then work on `Main`.

## Jacoco

Jacoco is a code coverage analysis tool for Java applications. It provides information on how much of the code is being executed during testing, enabling developers to identify untested or insufficiently tested areas of their code.

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/v1680807010/new_umyskf.png" width="200">
<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/v1680807010/new_2_bboswx.png" width="200">

We can see from here that the coverage is not great so far so we may need to write more tests!
