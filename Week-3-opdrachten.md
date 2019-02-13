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

