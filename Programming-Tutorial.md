This tutorial about how to program WiFi Relay 4CH board with Arduino IDE. Let's go step by step !
***
# Steps
1. Install Arduino IDE
2. Install ESP8266 boards
3. Hardware connection
4. Write simple program
5. Upload program

## Install Arduino IDE

* Go to [https://www.arduino.cc/en/Main/Software](https://www.arduino.cc/en/Main/Software) and download relevant Arduino software.
*  Then install Arduino IDE software.

## Install ESP8266 boards

You have to install ESP boards to Arduino IDE before use ESP8266. So, Please follow these steps.

* Run Arduino IDE 
* Go to File > Preference to Open preference window.
* Paste https://arduino.esp8266.com/stable/package_esp8266com_index.json URL into the board manager URLs.
![image](https://user-images.githubusercontent.com/34935773/64470557-bd091500-d162-11e9-8dd5-a4e7720624b2.png)
* Then click OK and close window.
* Now, Go to Tools > Board > Board manager 
![image](https://user-images.githubusercontent.com/34935773/64470596-6fd97300-d163-11e9-8bd9-9396580a32c6.png)
* Find ESP8266 in board manager window. make sure you have connected to the internet.
* Then select latest version and install it.
![image](https://user-images.githubusercontent.com/34935773/64470616-e8d8ca80-d163-11e9-8a98-97d78f25fbd0.png)
* This may take several minutes. Please wait until complete installation.
* If you have installed boards properly you will be able to find ESP8266 in boards menu. 
![image](https://user-images.githubusercontent.com/34935773/64470675-d57a2f00-d164-11e9-9d2e-89dc037e753d.png)
