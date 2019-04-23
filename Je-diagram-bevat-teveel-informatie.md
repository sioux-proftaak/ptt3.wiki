Dingen om op te letten

# Zorg dat je niet teveel details in een diagram zet

Vraag je af wat je met je diagram wil zeggen, wat je wil dat de lezer van je diagram onthoudt. Alles wat niet bijdraagt aan die boodschap, kun je weglaten. Ik ben dus altijd fan van zo klein mogelijke diagrammen.

Jullie voorgangers hebben eens gezegd dat jullie leraren juist willen dat je heel veel detail in je diagrammen stopt. Ze wisten alleen niet waarom jullie zoveel detail in je diagrammen moeten zetten. [Vraag dus altijd "waarom"](Vraag-altijd-"waarom").

Natuurlijk moet je wel zorgen dat je voldoende details in je diagrammen hebt. Zie bijvoorbeeld ook
* [[De diagrammen zijn niet consistent]]
* [[Er zijn geen/te weinig sequence en state diagrammen]]

# Let op dat je geen dingen dubbelop vermeldt

Als twee klassen een relatie hebben, dan betekent dat automatisch dat ze een member hebben met een pointer (of iets dergelijks) naar die andere klasse. Die hoef je niet meer zelf te vermelden. Het volgende voorbeeld is dus fout:

     +--------------------------+                     
     | Customer                 |                     
     +--------------------------+     orders +-------+
     | std::list<Order> orders  |----------->| Order |
     +--------------------------+            +-------+
     +--------------------------+
                               
# Wees voorzichtig met types van members of parameters

Zeker in het begin is het belangrijk dat je diagram weergeeft _welke_ informatie je klasse bevat (of je method nodig heeft). Het exacte type mag gerust tot later wachten. Dat heeft twee voordelen
* Je wil dat de lezer van je document zich concentreert op wat belangrijk is. De exacte types zijn vaak bijzaak
* Juist omdat ze bijzaak zijn, zul je merken dat je ze vaak verandert. Als ze dan niet in je diagram staan, hoef je dat diagram niet te updaten :-)

