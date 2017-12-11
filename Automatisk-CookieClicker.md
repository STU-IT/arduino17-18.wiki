# Automatisk CookieClicker, med mus

Projektet er lavet efter [Prince Of War's](https://www.youtube.com/channel/UC1IYqG_LnPGGmdRmtxG1BmQ) [video tutorial](https://youtu.be/OofAde10CRM) på YouTube.

Idéen er at sætte ledninger på en mus, så Arduinoen kan slutte strømmen, der hvor man ellers gør det med venstre musseknap.

## Build up
![fritzing](https://raw.githubusercontent.com/STU-IT/arduino17-18/master/projekter/auto%20cookie%20cliker/build_bb.png)

## Program kode
Her er ´Price of War`s kode fra youtube, med små ændringer.
``` c++
#define MOUSE_PIN 3

void setup() {
  // put your setup code here, to run once:
  pinMode (MOUSE_PIN, OUTPUT);
}

void loop() {
  // put your main code here, to run repeatedly:
  digitalWrite(MOUSE_PIN, HIGH);
  delay(100);
  digitalWrite(MOUSE_PIN, LOW);
  delay(100);
}
```
Se også [kode på github](https://github.com/STU-IT/arduino17-18/blob/master/projekter/auto%20cookie%20cliker/build.ino)