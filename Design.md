# Een design vs. een design-document

We maken onderscheid tussen
* Het maken van een design (vaak op kladjes, of een whiteboard)
* Het maken van een design document (met een tekstverwerker en diagrammen die door een tool getekend zijn)

Maak bij alle code die je schrijft altijd eerst een design. Als je daar (later) handig in bent, kun je misschien een design in je hoofd maken, maar als je probleem niet heel erg klein is, zul je vaak op zijn minst een of meer diagrammen op kladpapier maken. Of je daarna de tijd en de moeite neemt om ook nog een design-document te maken, hangt van de situatie af. Misschien is er een klant, of een projectleider, die erom vraagt. Misschien waren sommige teamgenoten niet betrokken bij het maken van het design, en snappen ze de klad-tekeningen niet. Misschien ook heb je een project dat lang loopt, en heb je het document nodig om nieuwe teamgenoten in te werken.

# Waarom een design

Je hebt vast al gehoord dat hoe later in het ontwikkelproces je een fout vindt, hoe duurder het is om hem te repareren. Binnen de proftaak zijn fouten die je vindt tijdens de eindoplevering het allerduurst: Je hebt geen kans meer om ze te herstellen, en je punt kan er van afhangen.

Ietsje minder duur zijn de fouten die je vindt tijdens het (handmatig) testen. Fouten die je vindt tijdens automatische tests of code-reviews zijn al goedkoper. Maar het aller goedkoopst is het natuurlijk om fouten te vinden voor je de code geschreven hebt: Tijdens de design-fase.

Om fouten te vinden in je design is het belangrijk dat je design voldoende details bevat. Daarna stel je je de vraag hoe bijvoorbeeld een klasse gaat werken. Welke berichten krijgt hij binnen? Wat moet hij dan doen? Welke informatie heeft hij dan nodig? Waar komt die informatie vandaan?

Om dat soort vragen te beantwoorden, begin je met het uitwerken van de scenarios (use-cases) die voor jouw systeem belangrijk zijn. Daarna ga je (misschien in je hoofd) "naspelen" wat er dadelijk in het echt gaat gebeuren. Als het echt ingewikkeld wordt, ga je sequence diagrammen of andere tekeningen maken om voor jezelf duidelijk te krijgen hoe je systeem gaat werken. Je zult merken dat dat misschien in het begin nog wat moeizaam gaat, maar al oefenend word je er steeds beter in. En al doende "groeit" je design, omdat je steeds meer detail toevoegt.

Belangrijk is dus dat je design voldoende details bevat. Verder moeten alle diagrammen consistent zijn, en er moet voldoende informatie zijn over het _gedrag_ van het systeem. Dat betekent sequence- en state-diagrammen.

Doel is om te ontdekken of alle interfaces, alle state-transities, goed gekozen zijn. Het is dus niet de bedoeling om alle sequence-diagrammen die je tijdens zo'n sessie misschien tekent in je designdocument te zetten (tenzij het scenario heel interessant is). Het is veel meer de bedoeling dat als ik volgende keer bij jullie kom met een vraag van "wat zou er gebeuren als...", je dan zegt: "ha, daar hebben we aan gedacht, dat gaat prima werken want...". Je wilt binnen je team het vertrouwen hebben dat je geen grote dingen over het hoofd hebt gezien.

# Meer voordelen van een design

Een design helpt je dus om al vroeg in het ontwikkeltraject fouten te vinden. Maar er zijn meer voordelen. Als je met je team het design hebt gemaakt, dan heb je daarna allemaal (als het goed is) een duidelijk beeld van wat je gaat maken. En dat beeld zal ook voor iedereen hetzelfde zijn. (Controleer dat wel voor de zekerheid door elkaar regelmatig te vragen wat je nu echt gaat doen).

Daarnaast helpt een design met het verdelen van werk. Vaak zien we dat iemand "de server" doet, en iemand anders "de client". Maar je zou bijvoorbeeld ook kunnen afspreken dat iemand klasse A maakt, en iemand anders klasse B. Een van die klasses zou communicatie kunnen zijn. Omdat dan 1 persoon beide zijden van de communicatie implementeert, heb je misschien minder last van communicatieproblemen.

# Het design document

Doel van een design document is niet (per se) om "het design te documenteren". Groepen die dat denken hebben vaak de neiging om 1 groot diagram te maken met daarin alle informatie, en dat in een word-documentje te kwakken. Daarna wordt het "over de muur gegooid", en mag de lezer zelf uitzoeken wat belangrijk is, en wat niet. En omdat zij het design (nog) niet kennen, is dat hard werken. Het is ongeveer hetzelfde als iemand die Nederlands wil leren een woordenboek te geven. Alles staat erin, maar je hebt als lezer (te) weinig houvast over wat nu belangrijk is en wat niet.

Probeer je in plaats daarvan voor te stellen dat je een nieuwe teamgenoot moet uitleggen hoe jullie systeem werkt. Dan laat je ook niet meteen het meest gedetailleerde klassediagram zien. Je begint misschien met een overzichtsplaatje van welke componenten er in het systeem zitten. Daarna vertel je iets over welke berichten die componenten uitwisselen, en nog weer later kun je vertellen over de interne werking van je client of je server, of de low-level details van de communicatie.

Probeer je design-document ook ongeveer zo op te bouwen. En zorg dan dat je in iedere fase van je verhaal diagrammen hebt die ondersteunen wat je wilt vertellen: Alles wat belangrijk is voor wat je wil zeggen moet erin staan, en alles wat niet belangrijk is mag je weglaten. Een design document (en zeker een enkel diagram in zo'n document) hoeft helemaal niet volledig te zijn. Het is altijd een vereenvoudigde weergave van de werkelijkheid, zodanig dat je de belangrijke dingen benadrukt, en de irrelevante weglaat.

Ik vergelijk een design document altijd met een aflevering van CSI. Duidelijk moet zijn
* **Wat** je systeem gaat doen (Use-cases, staan vaak al in het requirements document)
* **Wie** het gaat doen (welke systemen, componenten, klasses zijn er)
* **Hoe** ze het gaan doen (state- en sequence-diagrammen)
* **Waarom** ze het gaan doen: Op welke verschillende manieren had je dit probleem kunnen oplossen, en waarom heb je specifiek deze oplossing gekozen?
