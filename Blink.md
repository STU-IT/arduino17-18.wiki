# Blinkende diode

## Build: 
![](https://www.arduino.cc/en/uploads/Tutorial/ExampleCircuit_bb.png)
![blink circuit]()
Denne meget simple opgave kan laves med bare _en_ lysdiode. På billedet over over er der også en modstand, men den behøver vi ikke, for den er faktisk indbygget, netop i pin 13.   
Du skal bare sætte lysdiodens cathode (det længste ben) direkte i digital pin 13, og den korte, anoden i `GND`lige ved siden af.

Jeg ved ikke hvorfor den modstanden er med på billedet?

## Program kode
I `setup()` sætter vi `LED_BUILTIN` til at være i output-mode.  
```
void setup() {
  // initialize digital pin LED_BUILTIN as an output.
  pinMode(LED_BUILTIN, OUTPUT);
}
```
`LED_BUILTIN` er en konstant der er defineret på forhånd og oftest har værdien 13. Ddet ville se sådan her ufd i koden
```
#define LED_BUILTIN 13
```

Når systemet (Arduiono'en) er klar kører `loop()` hele tiden. Egentlig er det den indbyggede `boot-loader`der kalder `loop()` igen og igen og igen, for evigt.

Vi skal buge den til at tende og slukke lydioden.

Først sætter vi `LED_BUILTIN` til `HIGH`, venter et sekund, og sætter den til `LOW`, og venter lidt igen. 

```
void loop() {
  digitalWrite(LED_BUILTIN, HIGH);   // turn the LED on (HIGH is the voltage level)
  delay(1000);                       // wait for a second
  digitalWrite(LED_BUILTIN, LOW);    // turn the LED off by making the voltage LOW
  delay(1000);                       // wait for a second
}
```

__Sketch Sorce:__ [Blink.ino](https://github.com/STU-IT/arduino17-18/blob/master/distro_examples/01.Basics/Blink/Blink.ino)  


Prøv at ændre ventetiderne til noget kortere, noget der uens.  
Kan du få den til at morse S.O.S? [link til morse](https://da.wikipedia.org/wiki/Morsealfabet)

