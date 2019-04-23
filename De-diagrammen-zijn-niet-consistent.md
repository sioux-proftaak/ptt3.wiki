[De bedoeling van het design](https://github.com/kees-jan/ptt3/wiki/Design#waarom-een-design) is om zo vroeg mogelijk in het ontwikkelproces fouten te vinden. Daarnaast ga je het design misschien straks gebruiken om werk te verdelen. Dan is het belangrijk dat de diagrammen in je design consistent zijn. Een systeem dat niet consistent is, is zeker fout. En als jij bij het implementeren naar een ander diagram kijkt dan je collega, dan zal de code die jullie maken niet samenwerken.

# Dingen om op te letten

* Als een klasse in meerdere diagrammen staat, heeft hij in alle diagrammen dezelfde methods en dezelfde attributen
  * Uitzondering op deze regel is als je de methods en attributen weglaat. Dat mag (graag zelfs), als je diagram [anders te groot wordt](De-diagrammen-zijn-te-groot)
* Als in een sequence diagram een object van type A een bericht stuurt aan een object van type B, dan hebben in het klasse diagram A en B een relatie (in de goede richting)
* Als in een sequence diagram een object van type A een bericht ontvangt, dan heeft in het klasse diagram klasse A een methode met die naam
* Van elk state diagram is duidelijk bij welke klasse die hoort
  * Voor elk event in het state diagram heeft de betreffende klasse een methode (eventueel private)
  * Voor elke actie (of elk bericht dat verstuurd wordt), is er een methode
    * In de betreffende klasse (voor acties)
    * In de ontvangende klasse (voor berichten aan andere klasses). In dit geval hebben de twee klasses ook een relatie
