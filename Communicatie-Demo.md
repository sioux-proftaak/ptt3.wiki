# Waarom deze opdracht?

De skeleton-demo is relatief nieuw. Vroeger zagen we dat jullie in de design fase moeite hadden om "communicatie" op te nemen in het design. En tijdens de eindoplevering werkten componenten vaak niet samen, vanwege "communicatieproblemen".

Ook in het bedrijfsleven zie je vaak dat als een technologie nog nieuw is, je eerst een paar experimenten doet (prototypes), voordat je het goed en wel aan de gang hebt. En tijdens die experimenten doe je ook de ervaring op die nodig is om te bepalen hoe je die nieuwe technologie opneemt in je design.

Doel van deze opdracht is het opdoen van die ervaring: Weten hoe je communicatiecode schrijft die echt werkt, en weten hoe ongeveer je de communicatie-componenten in je design kunt zetten.

# Wat moet af zijn voor je hieraan kunt beginnen?

Voor je kunt beginnen, is het belangrijk te weten
* Uit welke (en hoeveel) onderdelen je systeem straks ongeveer gaat bestaan
  * Denk aan servers(laptop), Raspberry Pi, EV3, Arduino...
* Op welke manier die waarschijnlijk gaan communiceren
  * Denk aan TCP/IP, Serieel...

Als het goed is zijn beide vragen na je sales pitch wel ongeveer beantwoord.
* Het is met name belangrijk om te weten of je Adruino's gaat gebruiken, omdat je dan Serieel moet communiceren, en je de Linux code waarschijnlijk niet zomaar op de Arduino kunt gebruiken
* Of je laptops, Raspberry Pis of EV3s gebruikt is minder belangrijk. Het is alledrie Linux, dus de code kan voor alle drie waarschijnlijk hetzelfde zijn.

# Wat is de bedoeling?

## Schrijf functies/classes om communicatie op te zetten, en strings te versturen/ontvangen

De bedoeling is om deze functies later te gebruiken in je echte product. Zorg dus dat ze goed werken, en goed getest zijn.

* Kijk of het lukt om een lege string te versturen. Wat ontvang je aan de andere kant?
* Kijk of het lukt om een hele grote string (zeg 100 kilobyte) te versturen. Komt hij goed aan? Waarom wel/niet?
* Je code moet draaien op alle systemen die je gebruikt, en er moeten functies zijn voor alle protocollen (serieel, TCP/IP, ...) die je gebruikt.

Waarschijnlijk zul je, om zover te komen, een aantal experimenten doen en prototypes schrijven. Maar de bedoeling is dus dat het eindresultaat bruikbaar is in je echte product.

## Voor alle componenten in je systeem: Schrijf een eenvoudige applicatie die eenvoudige berichten verstuurt

Als je gekozen hebt voor de maze solver, dan bijvoorbeeld
* Een scanner die een "scan" bericht kan ontvangen, en dan een (hardcoded) doolhof terugstuurt
* Een printer die een "print" bericht met doolhof kan ontvangen, en die dan op het scherm zet
* Een server die naar de scanner een "scan" bericht stuurt, en het resultaat daarvan opstuurt naar de printer.

Denk nog niet al te hard na over het precieze protocol. Dat kan straks, als jullie aan het design gaan werken, verder worden uitgewerkt. Voor nu is een paar eenvoudige strings genoeg.

# Wat moet je hier nu verder mee?

In ieder geval heb je nu werkende functies voor communicatie, dus bij de oplevering zou je geen communicatieproblemen moeten hebben.

Omdat je nu al een volledig werkend systeem hebt, zou je later, als je gaat implementeren, aan "continuous integration" kunnen gaan doen. Je breidt de componenten die je nu hebt uit met "echte" functionaliteit. En dat doe je dan op zo'n manier, dat de communicatie tussen de componenten altijd blijft werken

Mogelijke werkverdeling
* Iemand implementeert de requirements voor de server
* Iemand implementeert de requirements voor de client
* Iemand zorgt voor de communicatie tussen de client en de server

Een paar dingen om op te letten:
* Zorg dat je de requirements in de goede volgorde implementeert. Als de server een bericht wil sturen, moet degene die communicatie doet, zorgen dat dat kan, en moet degene die de client doet zorgen dat dat bericht goed wordt afgehandeld. En misschien wil de client dan wel een bericht terugsturen.
* Degene die de communicatie doet, zit dan weer code in de client aan te passen, en dan weer in de server. Zorg er in je design dus voor dat de communicatie goed gescheiden is van de rest van de code.


