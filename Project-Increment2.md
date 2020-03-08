# Project Increment 2
[Code](https://github.com/jun0405/umkc449/tree/master/Project/Project)

[Images](https://github.com/jun0405/umkc449/tree/master/Project/Images/Images/Increment2)
***

# Technology I used:
* Android
* REST API
  * openweathermap.org
  * translate.yandex.net
* JSON

# How it works:
For increment 2, I am using API from translate.yandex.net. After a user selected a from and to language for translation and enter a text message for translation, I will then call the REST API for translate.yandex.net to perform language translation. As this REST API returns couple different fields and I only only interested in the translated text, I then parsed the JSON response extracted the one that I am interested in. Once I retrieved the data, I then show them on Android. In order to run REST API on Android with multiple input fields via async task, I had to pass the user selections/input as argument to the async task.

# Here is the start screen of the application:
![home](https://github.com/jun0405/umkc449/raw/master/Project/Images/Images/Increment1/home.PNG)

# I pressed the button `TRANSLATE`:
![translate_default](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment2/translate_default.PNG)

# I can select any from/to languages via dropdown:
![translate_dropdown](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment2/translate_dropdown.PNG)

# I can then selected the from/to languages and entered the text that I wish to perform translation. In this case, I will perform translation from English to Chinese for word "hello":
![translate_en_zh](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment2/translate_en_zh.PNG)

# Here is the translated output:
![translate_en_zh_translated](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment2/translate_en_zh_translated.PNG)

# I can also change the to language to Japanese:
![translate_en_jp](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment2/translate_en_jp.PNG)

# Here is the translated output:
![translate_en_jp_translated](https://github.com/jun0405/umkc449/blob/master/Project/Images/Images/Increment2/translate_en_jp_translated.PNG)




