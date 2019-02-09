**Deel A:**
Interrupts zorgen ervoor dat je bepaalde subroutines kan uitvoeren wanneer er verschillende events plaats vinden. Interrupts lijken een beetje op blocking en polling. Het combineert ook de beste eigenschappen van de twee. Hierdoor kan je code blijven uitvoeren terwijl het wacht op de interrupt. Interrupts zijn bedoeld om te gebruiken wanneer timing en consistentie belangrijk zijn. Ze zijn ook handig om te reageren op externe apparaten. Je moet niet te veel data in je interrupt stoppen. Hierdoor kan je main loop geen tijd krijgen om te runnen. Ook moet je je interrupt niet te vaak aanroepen.

**Deel B:**
**Opdracht B1:**
Wanneer je op PD0 drukt gaat PD5 aan, wanneer je op PD1 drukt gaat PD5 uit. Dit gebeurt door middel van een interrupt.

**Opdracht B2:**
Wij hebben deze opdracht gemaakt door middel van een variabele op te hogen wanneer er op het knopje wordt gedrukt.
Dus wanneer er op het knopje wordt gedrukt wordt het lichtje eronder "geselecteerd" en deze wordt dan aangezet.

Code van ISR_INT1 klasse:
`ISR( INT0_vect ) {if(definedBit < 7) definedBit++; PORTA = (1<<definedBit);}`

Video:

[Video week 2 opdracht B3](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/Week2OpdrachtB2.mp4)

**Opdracht B3:**
We hebben de opstelling voor het display segment overgenomen van de powerpoint en deze hebben we ook gebruikt om de letters te implementeren om deze te weergeven.
we hebben de letters en getallen in een array gedaan zoals hieronder te zien:

`const unsigned char nums[16] = {0b00111111, // 0 0b00000110, // 1 0b01011011, // 2 0b01001111, // 3 0b01100110, // 4 0b01101101, // 5 0b01111101, // 6 0b00000111, // 7 0b01111111, // 8 0b01101111, // 9 0b01110111, // A 0b01111100, // B 0b00111001, // C 0b01011111, // D 0b01111001, // E 0b11111111, //ERROR};`

Om ze daarna te testen hebben we een for- loop gemaakt die alle dingen in een array aanriep en in de display methode deed:

`int count = 0; while (1){display(count); if(count < 16){count++;}wait(1000);}`

Display methode:

`void display(int digit){PORTC=nums[digit];}`

Video:

[Video week 2 opdracht B3](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/Week2OpdrachtB3.mp4)


**Opdracht B4:**
Voor deze opdracht moesten we een effect toevoegen aan de segment display nadat we hadden gekeken naar de link in de opgave hebben we zelf een effect gemaakt.

Code:

`void patroontje(){ PORTC = 0b00000001; wait(200); PORTC = 0b00000010; wait(200); PORTC = 0b00000100; wait(200); PORTC = 0b00001000; wait(200); PORTC = 0b00010000; wait(200); PORTC = 0b00100000; wait(200); PORTC = 0b00000001; wait(200); PORTC = 0b00100010; wait(200); PORTC = 0b01000000; wait(200); PORTC = 0b00010100; wait(200); PORTC = 0b00001000; wait(200); PORTC = 0b00010100; wait(200); PORTC = 0b01000000; wait(200); PORTC = 0b00100010; wait(200);}`

Video:

[Video week 2 opdracht B3](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/Week2OpdrachtB4.mp4)
