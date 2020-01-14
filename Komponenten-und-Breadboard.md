# Benötigte Komponenente

1. Espressif WROOM ESP32
2. 0.96" OLED
3. DHT22
4. 28BYJ-48 stepper motor mit ULN2003 Treiber

1. Breadboard
2. Jumper Kabel
3. microUSB Kabel und Netzteil

# Verkabelung
1. ESP32
*       microUSB
*       Breadboard +	->  V5 (Pin 2)
*       Breadboard - 	-> GND (Pin 12) (Achtung, physikalischer pin 1 ist COM)

2. Motor/Treiber
*       Treiber 	->	ESP
*       GND 	-> 	BB-
*       VCC 	-> 	BB+
*       IN1	->	G27 (Pin 18)
*       IN2	->	G26 (Pin 20)
*       IN3	->	G25 (Pin 22)
*       IN4	->	G33 (Pin 24)

3. Jumper: verbunden
*	IN5, 6, 7: Nicht verbunden
*	A,B,C,D,E,F,G: Nicht verbunden
*	Motor
*	Motor	->	Motortreiber (Stecker)
*	DHT22 (Temperatur/Luftfeuchtigkeitssensor)
*	1 VCC	->	BB +
*	2 Data	->	G23
*	3 	-> 	Nicht verbunden
*	4 Erde	-> 	BB-

4. OLED: (GFX und SSD1306 Libraries)

![Fritzing Bild](https://camo.githubusercontent.com/ba84f87883990dc02fe6c12c6022878668f5a0b8/68747470733a2f2f692e696d6775722e636f6d2f7159686c306c452e706e67)

[Dateien zu Fritzing: Fritzing executable und passende Komponenten](https://github.com/jojo313/Fensteroeffner/tree/master/Fritzing)