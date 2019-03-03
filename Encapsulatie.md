# Encapsulatie

Je hebt geleerd dat als je een class maakt, je dingen `public` en `private` kunt maken. De bedoeling is dan dat alle methods die de gebruiker nodig heeft public zijn, en alle implementatiedetails private. Dat heeft verschillende voordelen:

* Onderhoudbaarheid: Je kunt alle private dingen naar hartenlust aanpassen, omdat je weet dat
toch niemand (anders) ze gebruikt. Als je de public dingen aanpast, moet je meer code reviewen, meer tests doen, en in het algemeen voorzichtiger zijn. 
* Robuustheid: Omdat de gebruiker van je class bepaalde (member) variabelen niet kan aanpassen, of bepaalde (member) functies niet kan aanroepen, weet je dat je object altijd in een consistente toestand is. Je hoeft minder defensief te programmeren. Dat levert uiteindelijk minder code op, en hoe minder code je schrijft, hoe minder fouten je maakt.

Encapsulatie is dus goed voor je code. En je kunt dat op meer plekken toepassen dan alleen in de `public` en `private` stukken van je classes.

## Encapsulatie in cpp files

In talen als java en C# hebben we geen onderscheid tussen `source` en `header` files. In C en C++ hebben we dat wel. En dat kun je gebruiken om te encapsuleren. In een header file zet je classes, functies en constantes die public zijn. Andere cpp files mogen de header file includen, en dan kunnen ze de dingen die erin staan gebruiken. In een cpp file zet je classes, functies en constantes die private zijn. Omdat ze niet in de header staan, kun je ze niet includen, en dus ook niet gebruiken, in andere cpp files.

## Encapsulatie in libraries

Encapsulatie kun je ook doen op [library-niveau](Maak libraries). Libraries hebben typisch een `inc` of `include` directory met daar in alle (public) h-files die anderen mogen gebruiken. Daarnaast is er vaak ook nog een `source` of `src` directory met daarin cpp-files, en h-files die alleen binnen de library gebruikt mogen worden. Zo'n h-file in een `src` directory komt overeen met de "package scope" in Java, of het "internal" keyword in C#
