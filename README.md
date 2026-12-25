# CAM

An ESP8266 sketch that reads a DHT11 (temperature and humidity) and an analog gas sensor and pushes the readings to a Firebase Realtime Database. The [CAMINFO](https://github.com/desmonub/CAMINFO) Android app reads them from there.

The sensor board:

![ESP8266 board wired to a DHT11 and a gas sensor](https://raw.githubusercontent.com/desmonub/CED/main/image.png)

`image.png` in this repo is the car that [CED](https://github.com/desmonub/CED) drives:

![Four wheel chassis with a motor driver and an ESP board](image.png)

## Hardware

- ESP8266 board (I compiled it for NodeMCU)
- DHT11, data pin on GPIO2 (D4 on NodeMCU)
- Gas sensor with an analog output, on A0

## Setup

1. Install ESP8266 board package 2.x in the Arduino IDE. It compiles with 2.7.4 and does not compile with 3.x.
2. Install the libraries: FirebaseArduino, ArduinoJson 5.x, DHT sensor library, Time.
3. In [camfin.ino](camfin.ino), fill in `FIREBASE_HOST`, `WIFI_SSID` and `WIFI_PASSWORD` at the top.
4. Upload and open the serial monitor at 115200.

Each loop pushes to `/Temperature`, `/Humidity` and `/Gas`, each entry being a server timestamp and a value. A gas reading above 300 also prints "Gas" on the serial monitor. There is no delay in the loop, so the database fills quickly.

## Does it still work?

Probably not as it is. FirebaseArduino was archived by its owners in March 2025 and pins an old certificate fingerprint, so I expect the connection to Firebase to fail today. I have only checked that the sketch compiles. The sketch also sends no authentication, so it needs database rules that let anyone write, which you should not leave on.

## Licence

GPL-3.0, see [LICENSE](LICENSE).
