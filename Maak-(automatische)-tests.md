# Maak automatische tests

Als je code wijzigt, of een feature toevoegt, dan wil je weten dat alle andere functionaliteit nog steeds werkt. Om dat te weten moet je gaan testen. En hoe meer functionaliteit je al af hebt, hoe meer je moet gaan testen. En hoe langer je dus bezig bent. Natuurlijk kun je proberen slim na te denken over welke features je moet testen, en welke features waarschijnlijk nog wel zullen werken, maar de ervaring leert dat je dan al snel iets over het hoofd ziet. Het gevolg: Je code werkt niet meer (helemaal), en je merkt het niet.

Daarom zijn wij erg fan van automatische tests. Dat zijn programma's die jouw code aanroepen, en dan controleren of het goede gebeurt. Zie bijvoorbeeld [dit voorbeeld](../blob/master/library/test/testCalculator.cpp). Goede tests zijn klein, eenvoudig, en runnen heel snel. Je typt bijvoorbeeld `make test`, en binnen een seconde worden honderden tests uitgevoerd. Veel sneller en veel nauwkeuriger dan je het met de hand zou kunnen.

Een paar jaar terug had ik een groepje dat de Rubik's kubus wilde oplossen. Als onderdeel daarvan hadden ze ook een simulator geschreven, waarbij alle 6 vlakken van de kubus werden geprint op het scherm, en je dan kon opgeven welk vlak welke kant opgedraaid moest worden. Daarna werden opnieuw alle zes vlakken van de kubus geprint. En iedere keer als iets in die simulator gewijzigd werd ging iemand met de hand naar het scherm staren, om te zien of de geprinte kubus wel op de goede manier veranderde, als je vlak zus-en-zo draaide. Ik bewonderde heel erg het geduld van die mensen, maar brr....


# Stop code die je wilt testen in een library

Als je (automatische) tests wilt maken, is het handig als de code die je wilt testen [in een library](Maak-libraries) zit. Je kunt dan je test-applicatie linken met die library. Er zijn andere mechanismen om hetzelfde voor mekaar te krijgen, maar libraries werken over het algemeen het handigst.

Als je dat consequent doet, heeft dat twee gevolgen, die hieronder beschreven worden.

# Anatomie van een library

Een library bestaat typisch uit 3 directories:

* `inc` of `include`: de h-files die de gebruikers van de library nodig hebben
* `src` of `source`: De cpp-files en private h-files (zie [[encapsulatie]]). Gebruikers van de library mogen dit niet includen
* `test`: De tests van de library

Zie [hier](../tree/master/library) voor een voorbeeld.

# (Bijna) alle code zit in een library

Omdat je zoveel mogelijk code wilt kunnen testen, moet je zorgen dat zo veel mogelijk code in een library zit. Je applicaties worden nog maar heel klein: Typisch 1 cpp file die niks anders doet dan zo snel mogelijk code uit je library aanroepen. Zie [hier](../tree/master/application) voor een voorbeeld

