# Project Increment3
[Code](https://github.com/jun0405/umkc449/tree/master/Project/Project)

[Images](https://github.com/jun0405/umkc449/tree/master/Project/Images/Images/increment4)
***
# Technology I used:
* Android
* REST API
  * openweathermap.org
  * translate.yandex.net
  * free.currconv.com
  * restcountries.eu
* JSON
# How it works:
For increment 4, I am using API from restcountries.eu. After a user entered a country code, I will then call the REST API for restcountries.eu to perform county info lookup. Once I retrieved the data, I then parse the return JSON object and then show the interesting ones on Android. In order to run REST API on Android with multiple input fields via async task, I had to pass the user's input as an argument to the async task (similar to increments 2 and 3).
# Here is the start screen of the application:
![CountryHome](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/increment4/CountryHome.PNG)
# Here is the retrieved info for input `CHN`:
![CountrySearch_CHN](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/increment4/CountrySearch_CHN.PNG)
# Here is the retrieved info for input `USA`:
![CountrySearch_USA](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/increment4/CountrySearch_USA.PNG)
# JUnit result
Here is the JUnit results for API layers

![JUnit](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/increment4/JUnit.PNG)