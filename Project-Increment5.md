# Project Increment5
[Code](https://github.com/jun0405/umkc449/tree/master/Project/Project)

[Images](https://github.com/jun0405/umkc449/tree/master/Project/Images/Images/increment5)
***
# Technology I used:
* Android
* REST API
  * openweathermap.org
  * translate.yandex.net
  * free.currconv.com
  * restcountries.eu
  * http.cat
* JSON
# How it works:
For increment 5, I am using API from http.cat. After a user entered a HTTP code, I will then call the REST API for http.cat to cat image lookup. Once I retrieved the image, I then convert the image into bitmap format and show the image on Android. The complicate part of this increment is how to retrieve the image back from Internet and how to display it. To do so, I wrote functions that can convert bitmap to string and vice verse.
# Here is the start screen of the application:
![HttpCatHome](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/increment5/HttpCatHome.PNG)
# Here is the retrieved info for input `200`:
![HttpCatSearch_200](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/increment5/HttpCatSearch_200.PNG)
# Here is the retrieved info for input `204`:
![HttpCatSearch_204](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/increment5/HttpCatSearch_204.PNG)
# Here is the retrieved info for input `404`:
![HttpCatSearch_404](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/increment5/HttpCatSearch_404.PNG)
