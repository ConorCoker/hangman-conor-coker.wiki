Currently our Words are stored in a HashMap of `<Int,Word>`. I went with a `HashMap` originally as I thought it may be easier to retrieve a random word from a `HashMap` i.e. use `java Random` class to get a random `Int` that is the key for our `Word` value. However, on further thought, an `ArrayList` can achieve the same goal by just retrieving a random index. So, I plan to now switch to an `ArrayList`.

![Screenshot of the HashMap of Word.](https://res.cloudinary.com/dapwn0cxa/image/upload/v1680265369/Screenshot_2023-03-31_132052_olkw52.png)

![Screenshot of new ArrayList of Word.](https://res.cloudinary.com/dapwn0cxa/image/upload/v1680265369/Screenshot_2023-03-31_132229_sulaf0.png)
