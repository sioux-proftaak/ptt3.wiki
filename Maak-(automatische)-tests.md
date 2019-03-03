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

