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