# Work in progress...

Wat je hier probeert te doen is encapsulatie. Als je een class maakt,
dan denk je na over wat je public en private maakt. Het idee is dan
dat de gebruiker van de class de public dingen mag gebruiken, en de
private dingen niet. En dat is weer goed voor de onderhoudbaarheid: Je
kunt alle private dingen naar hartelust aanpassen, omdat je weet dat
toch niemand (anders) ze gebruikt. Als je de public dingen aanpast,
moet je meer code reviewen, meer tests doen, en in het algemeen
voorzichtiger zijn.

Voor hele libraries wil je eigenlijk hetzelfde doen. Alle public
dingen zet je in de "interfaces" directory. Andere software die jouw library
gebruikt, mag daar aankomen. Alle private dingen zet je in de "source"
directory. Daar mag alleen jijzelf aankomen. En net als bij classes
betekent dat dat je alles in de source directory kunt aanpassen zonder
dat je je zorgen hoeft te maken of er misschien andere software is die
dat gebruikt. In de "interfaces" directory moet je voorzichtiger zijn.

