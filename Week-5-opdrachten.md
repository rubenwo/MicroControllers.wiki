Alle code van deze opdrachten staat op deze repo onder opdrachten week 5.

**Opdracht 1**

a. Toen we het programma lieten draaien constateerden we inderdaad dat deze code maar voor 2 digits was. 

b. Wij hebben 2 stukjes code veranderd waardoor dit programma op 4 digits kon schrijven, namelijk:
   * de display digits in displayDriverInit() aangepast van 1 naar 3. Dit had effect omdat de digits 0 t/m displaydigits 
     het aantal digits was wat kon worden aangestuurd.
   * beide for-loops in de main (onze DoAssignmentC) methode aangepast zodat deze ook met 4 digits om konden gaan.

c. Zie de code op de repo.

[Video week 5](https://github.com/rubenwo/MicroControllers/blob/develop/Videos/Week5Opdracht1&2.gif)


**Opdracht 2**

a. Zoals op de afbeelding wordt laten zien (TODO nog invoegen) worden er 4 digits op het display gezet. Dit doen wij door één voor één de getallen op het scherm te schrijven. Wij delen met behulp van de modulo functie, waardoor je steeds alleen het getal terug krijgt wat je op het scherm hoeft te schrijven. Wij gebruiken bij deze methode de spi_writeWord() functie die we eerder moesten maken voor deze opdrachten omdat dat hier goed van pas kwam.

b. Dit kon onze code van opdracht b3 al. Zie de repo van week 4.