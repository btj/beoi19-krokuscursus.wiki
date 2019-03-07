# Stellen spelkaarten

We willen een datastructuur waarmee we efficiënt kunnen opvragen of een gegeven spelkaart uit een spel van 52 spelkaarten al uitgedeeld is of niet. Als we aan elke kaart een uniek *code* tussen 0 en 51 toekennen, is dat heel eenvoudig:
```python
class StelSpelkaarten:
    def __init__(self):
        self._kaarten = [True] * 52  # Initieel bevat het stel alle kaarten

    def bevatKaart(self, code):
        return self._kaarten[code]

    def verwijderKaart(self, code):
        self._kaarten[code] = False
```
De methodes `bevatKaart` en `verwijderKaart` werken in constante tijd; beter kan niet! Het enige nadeel aan deze datastructuur is dat het opsommen van de kaarten in een stel lineair is in het totale aantal kaarten in een spel, in plaats van in het aantal kaarten in het stel.

# LinkedListSet

# Hashtabellen

We gebruiken `LinkedListMap` om een klasse `IntHashtable` te definiëren die een willekeurige verzameling van gehele getallen opslaat, en waarbij het nakijken of een gegeven getal in de verzameling zit

# Associatielijsten

**Oefening.** Definieer een klasse `LinkedListMap` die een *gelinkte lijst* gebruikt om een associatietabel (*map*) met associaties van *sleutels* met *waarden* op te slaan. Elke sleutel kan maar met één waarde geassocieerd worden, maar verschillende sleutels kunnen wel met dezelfde waarde geassocieerd worden. Elke knoop van de gelinkte lijst zal één sleutel en haar bijhorende waarde opslaan. Voorzie methodes `put(sleutel, waarde)`, die de gegeven sleutel met de gegeven waarde associeert (en een eventuele bestaande associatie overschrijft, `get(sleutel)`, die de waarde geassocieerd met de gegeven sleutel teruggeeft (of `None` als de lijst geen associatie met die sleutel bevat), en `remove(sleutel)`, die de associatie met de gegeven sleutel verwijdert (of niets doet als er geen dergelijke associatie is).

