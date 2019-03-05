# Definieer je eigen Python-types: klassen

Het voorbeeld hieronder definieert de klasse `ArrayList`, met een constructor `__init__` en drie methodes: de *inspectoren* `size`, `get`, en `contains`, en de *mutator* `add`.

```python
class ArrayList:
    def __init__(self):
        self._array = [0] * 16
        self._size = 0

    def size(self):
        return self._size

    def get(self, index):
        return self._array[index]

    def contains(self, x):
        for i in range(self._size):
            if self._array[i] == x:
                return True
        return False

    def add(self, x):
        if self._size == len(self._array):
            self._array = self._array + [0] * len(self._array) # Verdubbel de capaciteit
        self._array[self._size] = x
        self._size += 1

l = ArrayList()
assert l.size() == 0
l.add(10)
assert l.size() == 1
assert l.get(0) == 10
l.add(20)
assert l.size() == 2
assert l.get(0) == 10
assert l.get(1) == 20
```
Merk op dat de inspectoren `size` en `get` in *constante tijd* eindigen: hun uitvoeringstijd hangt niet af van het aantal elementen in de `ArrayList`. De inspector `contains` daarentegen werkt in *lineaire tijd*: haar uitvoeringstijd hangt in het slechtste geval af van het aantal elementen in de `ArrayList`.

Het verhaal is iets ingewikkelder voor de methode `add`: als de capaciteit van de `ArrayList` voldoende is, werkt ze in constante tijd. Als er echter geen plaats meer vrij is voor het nieuwe element, maakt de methode evenveel nieuwe plaatsen bij als er al zijn; dan is de looptijd dus lineair in het aantal elementen. In het slechtste geval is `add` dus lineair. 

Echter, als we kijken naar de *afgeloste* (Eng.: *amortized*) tijdscomplexiteit van `add`, dan ziet het er beter uit: als we kijken naar de totale looptijd van het achtereenvolgens toevoegen van veel elementen, dan zal die totale looptijd lineair zijn in het aantal toegevoegde elementen. Daarom spreken we van een afgelost lineaire methode.

De `ArrayList` is een voorbeeld van een *datastructuur*: een specifieke manier om gegevens op te slaan. Verschillende datastructuren verschillen o.a. in de tijdscomplexiteit van de verschillende operaties die je erop kunt uitvoeren. Bv.: er bestaan datastructuren waarvoor `contains` in constante tijd werkt. Afhankelijk van het soort gebruik dat je wil maken van de datastructuur, zal dus de ene of de andere datastructuur optimaler presteren.