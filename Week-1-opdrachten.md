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

**Opdracht B4:**

We hebben voor deze opdracht een lichtreeks gemaakt die achter elkaar switch zoals zo te zien is in de demo.

Code:

`int main(void){DDRD = 0b11111111;PORTD = 0b00000001;int down = 0;while(1){if(down == 0){PORTD = PORTD<< 1;}else{PORTD = PORTD >> 1;}if(PORTD & 0x80){down = 1;}if(PORTD & 0x01){down = 0;}wait(100);}return 1;}`

Video:

[Video week 1 opdracht B4](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/OpdrachtB4.mp4)

**Opdracht B5:**

Wij hebben een lichttechniek geïmplementeerd met een array die een patroon heeft.

Code:

`typedef struct {unsigned char data;unsigned int delay ;} PATTERN_STRUCT;PATTERN_STRUCT pattern[] = {{0x00, 100}, {0x01, 100}, {0x02, 100}, {0x04, 100}, {0x10, 100}, {0x20, 100}, {0x40, 100}, {0x80, 100},{0x00, 100},{0xAA,  50}, {0x55,  50},{0xAA,  50}, {0x55,  50},{0xAA,  50}, {0x55,  50},{0x00, 100},{0x81, 100}, {0x42, 100}, {0x24, 100}, {0x18, 100}, {0x0F, 200}, {0xF0, 200}, {0x0F, 200}, {0xF0, 200},{0x00, 0x00}};int main(void){DDRD = 0b11111111;while (1==1){int index = 0;while( pattern[index].delay != 0 ){PORTD = pattern[index].data;wait(pattern[index].delay);index++;}}return 1;}` 

Video:

[Video week 1 opdracht B5](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/OpdrachtB5.mp4)

**Opdracht B6:**

Bij deze opdracht hebben we even wat problemen gehad met het aansturen maar nadat dit was opgelost hebben we de rest van de code goed kunnen implementeren.

Code:

`int main(void){DDRD = 0b11111111;int delay = 1000;int fast = 0;while (1){if(PINC & 0b00000001){if(fast == 0){delay /= 4;fast = 1;}else{fast = 0;delay *=4;}}PORTD = 0b11111111;wait(delay);PORTD = 0b00000000;wait(delay);}return 1;}`

Video:

[Video week 1 opdracht B6](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/OpdrachtB6.mp4)

**Opdracht B7:**

Deze opdracht vonden we alledrie het moeilijkst vooral door de combinatie van zelf een elektrisch circuit in elkaar zetten en het goed programmeren software. toen we dit de eerste keer probeerde lukte het niet meteen maar omdat we de code en het elektrisch circuit opnieuw maakte zullen we nooit weten waar het probleem aan lag. Toen we alles opnieuw hadden opgezet werkte het wel 1x. 

Code:

`void setCharliePlexingLed(int lednr){switch (lednr){case 0:DDRA = 0b00000011;PORTA = 0b00000001;break;case 1:DDRA = 0b00000011;PORTA = 0b00000010;break;case 2:DDRA = 0b00000110;PORTA = 0b00000010;break;case 3:DDRA = 0b00000110;PORTA = 0b00000100;break;case 4:DDRA = 0b00000101;PORTA = 0b00000100;break;case 5:DDRA = 0b00000101;PORTA = 0b00000001;break;}}int main(void){int ledNr = 0;while(1){setCharliePlexingLed(ledNr);ledNr++;if(ledNr > 5){ledNr = 0;}wait(1000);}`

Video:

[Video week 1 opdracht B7](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/OpdrachtB7b.mp4)