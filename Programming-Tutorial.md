This tutorial about how to program WiFi Relay 4CH board with Arduino IDE. Let's go step by step !
***
# Steps
1. Install Arduino IDE
2. Install ESP8266 boards
3. Write a simple program
4. Hardware connection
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

## Write a simple program
Let's write a simple program for WiFi Relay 4CH ! Follow these steps.
* Open Arduino IDE
* Go File > New to open sketch
* Write down following code. If you don't have any idea about [click here](https://github.com/CircuitUp/WiFi_Relay_4CH/wiki) to view pinout of WiFi Relay 4CH.
```cpp
#define Relay1 4  //Relay 1 is connected to GPIO 4
#define Relay2 5  //Relay 2 is connected to GPIO 5
#define Relay3 12 //Relay 3 is connected to GPIO 12
#define Relay4 13 //Relay 4 is connected to GPIO 13
#define Delay 500 //Delay in ms
void setup() {
  //Define GPIO 4,5,12,13 as outputs
  pinMode(Relay1,OUTPUT); 
  pinMode(Relay2,OUTPUT);
  pinMode(Relay3,OUTPUT);
  pinMode(Relay4,OUTPUT);
}

void loop() {
  digitalWrite(Relay1,HIGH);
  digitalWrite(Relay2,HIGH);
  digitalWrite(Relay3,HIGH);
  digitalWrite(Relay4,HIGH);
  delay(Delay);
  digitalWrite(Relay1,LOW);
  digitalWrite(Relay2,LOW);
  digitalWrite(Relay3,LOW);
  digitalWrite(Relay4,LOW);
  delay(Delay);
  digitalWrite(Relay1,HIGH);
  digitalWrite(Relay2,LOW);
  digitalWrite(Relay3,LOW);
  digitalWrite(Relay4,LOW);
  delay(Delay);
  digitalWrite(Relay1,LOW);
  digitalWrite(Relay2,HIGH);
  digitalWrite(Relay3,LOW);
  digitalWrite(Relay4,LOW);
  delay(Delay);
  digitalWrite(Relay1,LOW);
  digitalWrite(Relay2,LOW);
  digitalWrite(Relay3,HIGH);
  digitalWrite(Relay4,LOW);
  delay(Delay);
  digitalWrite(Relay1,LOW);
  digitalWrite(Relay2,LOW);
  digitalWrite(Relay3,LOW);
  digitalWrite(Relay4,HIGH);
  delay(Delay);
}
```

## Hardware connection
To upload program you have to use TTL converter(showing below) or you can use Arduino UNO by removing Atmega328 as same as TTL convertor.

![image](https://user-images.githubusercontent.com/34935773/64472284-a3bf9300-d179-11e9-8624-b34081cae90e.png)

Make connection between WiFi Relay 4CH and TTL converter

| WiFi Relay Pin| TTL Converter Pin|
| --- | --- |
|3v3| 3v3|
|GND|GND|
|GPIO0|GND|
|RX|TX|
|TX|RX|


**NOTE** : 
Some TTL converters are using resistor voltage divider instead of voltage regulator. Hence them can't provide required current. Then some TTL will note be able to perform well. In that case **Disconnect WiFi Relay 3v3** line and **Power up WiFi relay using 100-240V AC** current. Then try again !

## Upload Program
* Use following settings in Arduino IDE. and also make sure selected COM port is proper one.
* After upload the program, remove all TTL connection and power up by 100-240 V AC.
* Enjoy !

![image](https://user-images.githubusercontent.com/34935773/64472596-76291880-d17e-11e9-9bed-4a9af2f74b38.png)

