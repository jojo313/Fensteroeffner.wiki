# **Problem**

Um zu hohe Luftfeuchtigkeit und Schimmel zu verhindern, sollte man regelmäßig lüften. Dass ist zeitaufwändig, und kann in einem stickigem oder sehr kalten Raum im Winter resultieren. Ein automatisiertes Lüftsystem ist also nötig.




# Features:

### Öffnung des Fensters
Ein Fenster oder eine Tür kann mithilfe eines Motors geöffnet oder geschlossen werden. Dafür muss die Klinke allerdings offen sein.

**Vorteil:** Einfachheit des Systems

**Nachteil:** Einbruchsichrheit auf den niederen Stockwerken




### Steuerung per Telegram

Der Fensteröffner ist dank der WLAN Funktionalität des ESP32 über einen Telegram bot zu erreichen. Mithilfe von `/befehl` Befehlen können Daten abgerufen werden, wie zum Beispiel `/data`. Dieser Befehl fragt die Sensordaten an, und gibt die Temperatur und Luftfeuchtigkeit aus.
Mithilfe von `/help` im Telegram Bot können weitere mögliche Befehle angezeigt werden.

![](https://i.imgur.com/lYejcsx.png)

**Vorteile**: Die Nutzung der [Bot API](https://core.telegram.org/bots) ermöglicht eine saubere und schöne UI. 
Der Telegram bot ist außerdem über das Internet erreichbar, nicht nur aus dem lokalen Netzwerk herraus. Die Verbindung erfolgt dabei über die Server von Telegram LLC, wodurch keine potentiell sicherheitskritischen port forwards nötig sind. Telegram Bots können in Gruppenchats eingeladen werden.
Telegram hat eine offene API, weswegen clients für alle Platformen verfügbar sind (Android, iOS, Windows Phone, Windows, OSX, Linux, linux terminal, Web (browser)).

Mit Telegram sind geplante Nachrichten möglich, was Zeitsteuerung einfach und barrerierefrei (keine Programmierung nötig) macht.

**Nachteile:** Abhängigkeit von Telegram. Eine Internet Verbindung ist immer nötig. Die Nutzung ist auch nur mit einem Telegram Konto möglich. 