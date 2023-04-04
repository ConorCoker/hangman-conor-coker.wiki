# Changes I have implemented

## `Word`

![](https://res.cloudinary.com/dapwn0cxa/image/upload/v1680636135/1_yew3dd.png)

The first change I have made is to remove the `maxGuesses` variable from word. The reason for this was as I don't think it is necessary for the user to decide how many turns a `word` should have as some players may find certain words harder than another. The main reason for this change however, was to make it easier to implement the `renderMan()` method as I didn't like calculating the mans state based on a percentage of turns left as this meant it would not change on each wrong guess and that is not what users would be familiar with when playing hangman. Each game now has a fixed wrong guess number of 6. 

## `getRandomWord()` in `WordAPI`

![](https://res.cloudinary.com/dapwn0cxa/image/upload/v1680636135/2_lpd1zo.png)

The next change I made was changing the return type of this method to be a `Word` instead of `Word?` the `Word` will not never be null leading to a more null safe program. Instead of returning null the method will now attempt to return a `Word` of a lesser difficulty if the requested difficulty is not present in `WordAPI`

## `Game Class`

![](https://res.cloudinary.com/dapwn0cxa/image/upload/v1680636136/3_dpznsz.png)

