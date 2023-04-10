# Implementing Klint into the project 

![](https://res.cloudinary.com/dapwn0cxa/image/upload/v1681144014/linting1_ocxld4.png)

To use Klint we add this into our `build.gradle` file.

![](https://res.cloudinary.com/dapwn0cxa/image/upload/v1681144014/linting2_kknoup.png)

Some "wildcard" imports i.e. imports with * instead of a specific import were causing issues...

![](https://res.cloudinary.com/dapwn0cxa/image/upload/v1681144014/linting3_fu1bsh.png)

To fix this we need to be more specific... as seen above. 

![](https://res.cloudinary.com/dapwn0cxa/image/upload/v1681144014/linting5_z8gvck.png)

Building our project showing no issues found.