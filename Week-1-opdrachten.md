Welcome to the MicroControllers wiki!

Deelnemers: Olaf van Wijngaarden, Ruben Woldhuis en Bart van Es.

Hier beschrijven wij de opdrachten die wij moesten maken voor het vak microcontrollers.
Bij elke opdracht waar iets geprogrammeerd moest worden hebben wij een video gemaakt met een demo.

**Opdracht A1:**
We hebben een van de borden opgehaald om hiermee het practicum te kunnen doen.

**Opdracht A2:**
We hebben alle benodigde programma's geïnstalleerd en toen hebben we geprobeerd code op het board te runnen. Dit kregen we eerst niet voor elkaar maar nadat we erachter kwamen dat we de verkeerder versie van BIGAVR hadden gedownload konden we wel het programma uploaden.

[Video week 1 opdracht A2](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/opdrachtA2.mp4)

**Opdracht B1:**


**Opdracht B2:**


`int main(void){DDRD = 0b11111111; while(1){PORTD = 0b1000000;Wait(250);PORTD = 0b0100000;wait(250);}}`
