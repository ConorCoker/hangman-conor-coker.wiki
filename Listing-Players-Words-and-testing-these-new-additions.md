# Listing Players and Words

As you can see from our `displayMenu` function, we need methods to display all `Players` and all solved `Words` and also update/delete `Players` and also display a global leaderboard to show all player stats.

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/v1681137319/menu_tpluvv.png" alt="Main menu that is displayed to user" width="500"/>

The following methods are used to implement these features:

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/v1681137569/lisitng_and_delting_updating_methods_cxgtam.png" alt="listing and deleting/updating methods" width="500"/>

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/v1681137674/solved_y8ybsj.png" alt="solved words method" width="500"/>

# Testing these new features

## `PlayerAPITest`

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/v1681137757/deleting_player_tests_wucd4s.png" alt="deleting player tests" width="500"/>

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/v1681137770/updating_player_tests_xzrxwi.png" alt="updating player tests" width="500"/>

The above tests are designed to test every outcome, such as trying to delete an account that does not exist or deleting an account but entering incorrect password.

## `WordAPITest`

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/v1681137770/list_test_1_qimwmk.png" alt="word API test" width="500"/>

# Coverage

We can now see that our coverage for Models and Controllers (which is what we are testing) is improving!

<img src="https://res.cloudinary.com/dapwn0cxa/image/upload/v1681138093/coverage_k3imk8.png" alt="code coverage screenshot" width="500"/>

# What's Next?

As we are nearing the end of this project, next I will add ktlint to my project. This will check the project for programmatic and stylistic issues thus making my project of a more professional standard. 

