Als je project groter wordt, wil je graag kunnen zien welke applicatie/library welke andere nodig heeft. Daarnaast wil je vooral je libraries goed [encapsuleren](Encapsulatie). Een van de technieken om daarvoor te gebruiken is om in een `#include` geen `..` te gebruiken. Als je toch een header file nodig hebt die niet in je huidige directory (of een subdirectory) staat, dan moet je in de makefile een `-I` argument toevoegen dat naar die directory wijst

Dat heeft de volgende voordelen
* Alle dependencies op andere projecten staan in de Makefile. Je hoeft dus niet individuele cpp of h files te bekijken
* Dat betekent ook minder werk als je je project naar een andere plek verhuist. Je hoeft alleen maar de Makefiles bij te werken, en niet iedere cpp of h file
* In je Makefile kun je snel zien dat je alleen `inc` directories include. En dat is weer goed voor [[encapsulatie]] 