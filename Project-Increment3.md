# Project Increment3
[Code](https://github.com/jun0405/umkc449/tree/master/Project/Project)

[Images](https://github.com/jun0405/umkc449/tree/master/Project/Images/Images/Increment3)
***

# Technology I used:
* Android
* REST API
  * openweathermap.org
  * translate.yandex.net
  * free.currconv.com
* JSON

# How it works:
For increment 3, I am using API from free.currconv.com. After a user selected a from and to currency for conversion and enter a number for conversion, I will then call the REST API for free.currconv.com to perform currency conversion. Once I retrieved the data, I then multiple the conversion ratio with dollar amount then show them on Android. In order to run REST API on Android with multiple input fields via async task, I had to pass the user selections/input as argument to the async task (similar to increment 2).

# Here is the start screen of the application:
![home](https://github.com/jun0405/umkc449/raw/master/Project/Images/Images/Increment1/home.PNG)

# I pressed the button `Currency`:
![currency_home](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment3/currency_home.PNG)

# I can select any from/to currency via dropdown:
![currency_dropdown](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment3/currency_dropdown.PNG)

# I can then selected the from/to currency and entered the dollar amount that I wish to perform conversion. In this case, I will perform conversion from `USD` to `EUR` for `1` dollar:
![currency_input1](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment3/currency_input1.PNG)

# Here is the conversion output:
![currency_convert1](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment3/currency_convert1.PNG)

# Here is the conversion from Google:
![currency_google2](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment3/currency_google1.PNG)

# Here is the same example but with `123` dollar:
![currency_input1_1](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment3/currency_input1_1.PNG)

# I can also change the to currency to `AUD`:
![currency_input2](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment3/currency_input2.PNG)

# Here is the conversion output:
![currency_convert2](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment3/currency_convert2.PNG)

# Here is the conversion from Google:
![currency_google2](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment3/currency_google2.PNG)

# Here is the same example but with `1234` dollar:
![currency_input2_1](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment3/currency_input2_1.PNG)



