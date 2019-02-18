**Deel A**
**Opdracht 1:**
Om de LCD op te starten druk je op het knopje E om het naar de LCD toe te schrijven.

**Opdracht 2:**
D7/D4: is characters die gemaakt kunnen worden door middel van combinaties.
D3: Display Aan/Uit.
D2: Control: Aan/Uit
D1: Cursor om de vakjes te selecteren.
D0: Als hij op 1 staat gaat het blinken, als hij op 0 staat gaat blinkt hij niet.
E: is voor executen van de command.
RS: schrijft naar de DDRAM.

**Opdracht 3:**
In de simulator:
Eerst moet alles aangezet worden door middel van het executen van D3+D2+D1+D0.
Dan moet alles door middel van RS geschreven naar de DDRAM.
Dan kan er een karakter gemaakt worden door middel van het combineren van D7+D6+D5+D4.

In C code:


**Opdracht 4:**
In de simulator:
Wanneer de stappen in opdracht 3 gevolgd zijn kan er door middel van D4+D3 schrijven alle karakters naar links doen.
En door middel van D4+D3+D2 aan te zetten en dan te executen kan je alle tekens naar rechts doen.

**Deel B:**

**Opdracht 1:**
We hebben deze opdracht uitgevoerd door middel van het maken van een lcd.h en een lcd.c.
Omdat dit meerdere klasses zijn zetten we de code van deze opdracht niet op de wiki gezet maar deze staat wel in repo.

**Opdracht 2:**
Toen we de methodes hadden gemaakt om de lcd aan te sturen was het weergeven van het aantal klikken niet meer erg ingewikkeld.
We tellen het aantal klikken door een variabele in de code.

Code is te vinden in de repo.

Video:

[Video week 3 opdracht B2](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/Week3Opdracht2.mp4)

**Opdracht 3:**
Deze opdracht hebben wij gedaan met behulp van het veranderen van de ISR en de pulse pattern.
Door dit gedaan te hebben knipperde de lichten heel snel achter elkaar.

Nieuwe ISR:

`ISR(TIMER2_COMP_vect){if((++counter) > pulse_pattern[pulse_counter]){PORTD ^= 1;pulse_counter = (pulse_counter+1)%2; counter = 0;}}`

Video:

[Video week 3 opdracht B3](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/Week3Opdracht3.mp4)


