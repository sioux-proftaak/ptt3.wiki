# Maak libraries

Vaak zien we tijdens code-reviews op verschillende plekken dezelfde (of soortgelijke) code staan. De bedoeling was dan kennelijk om code te delen. Vooral bij communicatie-code komt dat veel voor, maar we zien het ook vaak bij code waarin constanten worden gedefinieerd, zoals machine types.

Het nadeel van meerdere kopietjes van je code hebben, is dat je bugs op meerdere plekken moet oplossen. Vaak wordt dat vergeten, waardoor de kopietjes niet (meer) exact hetzelfde zijn. Dan moet je gaan onthouden welke bug in welk kopietje is opgelost, en/of gaan je collega's dezelfde bug vinden en (op een andere manier) repareren. Da's verspilling van tijd, en dus jammer.

De oplossing is om die gedeelde code op een centrale plek te zetten, en overal te verwijzen naar die centrale plek.

## Header files delen

Gedeelde h-files zet je in een `inc` of `include` directory. Overal waar je die include files nodig hebt, geef je aan de compiler de `-I` vlag mee, met daarachter het pad van de `inc` directory. Dat doe je het best in de `Makefile`, in de variabele `CPPFLAGS`. Zie bijvoorbeeld [hier](../blob/master/library/src/Makefile) voor een voorbeeld. 

## Code delen

Gecompileerde cpp-files kun je samenvoegen in een statische library (een `*.a` file). Dynamische libraries zijn ook mogelijk, maar die zijn wat moeilijker in het gebruik. Om zo'n `*.a` file te maken, voeg je al je `*.o` files samen met het `ar` commando. `ar` is een soort zip, behalve dan dat het files genereert die de compiler begrijpt. Zie [hier](../blob/master/library/src/Makefile) voor een voorbeeld. 

Om dan de library te gebruiken, moet je tegen de linker met de `-L` vlag zeggen waar die staat, en daarna met de `-l` vlag dat hij ermee moet linken. Let hierbij op de naamgeving: Namen van libraries zijn altijd van de vorm `libiets.a`, en als je er dan mee wilt linken gebruik je `-l iets`, dus zonder de `lib`, en zonder de `.a`. Zie [hier](../blob/master/application/Makefile) voor een voorbeeld. 

De volgorde waarop je dingen aan de linker geeft, is belangrijk. de `-l` aanwijzingen staan altijd achter de `.o` files. Als je een library "a" hebt die een andere library "b" nodig heeft, dan zet je b achter a, dus `-la -lb`.

# Verder lezen
Zie ook [[Maak (automatische) tests]] en [[encapsulatie]]