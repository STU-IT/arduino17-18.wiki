# Blinkende diode

## Build: 
![](https://www.arduino.cc/en/uploads/Tutorial/ExampleCircuit_bb.png)
Denne meget simple opgave kan lves med bare _en_ lysdiode. På billedet over over er der også en modstand, men den behøver vi ikke, for den er faktisk indbygget, netop i pin 13.   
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


__Sketch Sorce:__ [Blink.ino](https://github.com/STU-IT/arduino17-18/blob/master/distro_examples/01.Basics/Blink/Blink.ino)  
