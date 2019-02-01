Welcome to the MicroControllers wiki!

Deelnemers: Olaf van Wijngaarden, Ruben Woldhuis en Bart van Es.

Hier beschrijven wij de opdrachten die wij moesten maken voor het vak microcontrollers.
Bij elke opdracht waar iets geprogrammeerd moest worden hebben wij een video gemaakt met een demo.

**Opdracht A1:**
We hebben een van de borden opgehaald om hiermee het practicum te kunnen doen.

**Opdracht A2:**
We hebben alle benodigde programma's geïnstalleerd en toen hebben we geprobeerd code op het board te runnen. Dit kregen we eerst niet voor elkaar maar nadat we erachter kwamen dat we de verkeerder versie van BIGAVR hadden gedownload konden we wel het programma uploaden.

**Opdracht B1:**

1. Hoe groot is het program memory van ATmega128?
   De program memory size is 128kb
2. Wat is het adres van Data direction register van PORTE?
   Het adres is 9.
3. Hoeveel RS232 Poorten zitten er op het BIGAVR6 development board?
   2 poorten
4. Op welke pin van de microcontroller zit de ingang voor Analog digitalconverter channel 1?
   Pin 60
5. Hoe groot is het data geheugens van de microcontroller maximaal?
   Het datageheugen is 4kb
6. Hoeveel I/O-registers zijn er op de ATmega128?
   Er zijn 53 I/O-registers op de ATmega.
7. De pinnen van PORTA kunnen met een weerstand naar 0V (pull down) of met een weerstand naar de +5V 
   verbonden worden (pull up). Hoe is dat standaard ingesteld op het BIGAVR6 development board?
   Pull-down


**Opdracht B2:**

Wij hebben dit toegepast door middel van de volgende code:
`int main(void){DDRD = 0b11111111; while(1){PORTD = 0b1000000;Wait(500);PORTD = 0b0100000;wait(500);}}`
Deze code zorgt ervoor dat de lampjes afwisselen elke 500 ms.

Video:

[Video week 1 opdracht B2](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/opdrachtA2.mp4)

**Opdracht B3:**

We hebben eerst gecheckt wanneer een knop wordt ingedrukt en als deze dan wordt ingedrukt wordt sturen we een signaal naar het lampje dat deze aangaat.
Code:
`int main(void){DDRD = 0b11111111;PORTC = 0x10;while (1){if (PINC & 0b00000001){PORTD = 0b10000000;wait(50);PORTD = 0b00000000;}else{PORTD = 0x00;}}return 1;}`

Video:

[Video week 1 opdracht B3](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/OpdrachtB3.mp4)