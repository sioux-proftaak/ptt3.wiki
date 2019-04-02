Het is de bedoeling dat je code zo leesbaar, zo onderhoudbaar mogelijk is. Commentaar kan daarbij helpen, maar vaak werkt het averechts. Bijvoorbeeld als het commentaar precies hetzelfde zegt als de code. Of als een van je collega's wel de code heeft aangepast, maar niet het commentaar, zodat het commentaar niet (meer) klopt.

Daarom de vuistregel: Probeer eerst duidelijkere code te schrijven. Pas als dat echt niet meer lukt, gebruik dan commentaar.

Vaak zien we drie soorten commentaar:
* Commentaar dat beschrijft _wat_ een stuk code doet.

  In dat geval is het vaak beter om een nieuwe functie te maken, waarbij de functie naam zegt wat de code doet, en de body dan de implementatie is.

* Commentaar dat beschrijft _hoe_ de code iets doet

  Dit is het geval als je bijvoorbeeld boven een regel C++ code in het Engels (of Nederlands) wat die regel code doet. Dit soort commentaar kan eigenlijk altijd gedelete worden. Je mag aannemen dat iedereen C++ kan lezen

* Commentaar dat beschrijft _waarom_ code iets doet

  Dit is eigenlijk het enige nuttige commentaar, omdat je die informatie niet op een andere manier in je code kwijt kunt.
