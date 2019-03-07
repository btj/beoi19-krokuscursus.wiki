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

**Oefening.** Definieer een klasse `LinkedListSet` die een verzameling van gehele getallen opslaat in de vorm van een (enkel) gelinkte lijst. Voorzie methodes `add` (die het element niet toevoegt en `False` teruggeeft als het element al in de lijst zit, en anders `True` teruggeeft), `contains`, en `remove` (die `False` teruggeeft als het element niet in de lijst zat, en anders `True`). Voorzie ook methodes `isEmpty` en `removeFirst` (die het eerste element in de lijst teruggeeft en verwijdert uit de lijst). **Schrijf een uitgebreide testsuite voor deze klasse, met `assert`.**

**Hint:** Deze klasse is gemakkelijker te schrijven als je gebruik maakt van een *dummy-knoop* vooraan de lijst, waarvan de waarde niet meetelt.

# Hashtabellen

We gebruiken `LinkedListSet` om een klasse `IntHashSet` te definiëren die een willekeurige verzameling van gehele getallen opslaat, en waarbij het nakijken of een gegeven getal in de verzameling zit (met methode `contains`), het toevoegen van een element (met `add`), en het verwijderen van een element (met `remove`) doorgaans in constante tijd gebeuren.

```python
class IntHashSet:
    def makeBuckets(self, count):
        self._buckets = []
        for i in range(count):
            self._buckets.append(LinkedListSet())
    def __init__(self):
        self._maxFillFactor = 0.5
        self._size = 0
        self.makeBuckets(16)
    def size(self):
        return self._size
    def fillFactor(self):
        return self._size / len(self._buckets)
    def berekenHash(self, x):
        return x % len(self._buckets)
    def getBucket(self, x):
        return self._buckets[self.berekenHash(x)]
    def add(self, x):
        added = self.getBucket(x).add(x)
        if added:
            self._size += 1
            if self.fillFactor() > self._maxFillFactor:
                self.makeMoreBuckets()
        return added
    def contains(self, x):
        return self.getBucket(x).contains(x)
    def remove(self, x):
        removed = self.getBucket(x).remove(x)
        if removed:
            self._size -= 1
        return removed
    def makeMoreBuckets(self):
        oldBuckets = self._buckets
        self.makeBuckets(len(oldBuckets) * 2)
        for oldBucket in oldBuckets:
            while not oldBucket.isEmpty():
                element = oldBucket.removeFirst()
                self.add(element)

t = IntHashSet()
assert t.add(1)
assert t.add(17)
assert t.add(0)
assert t.add(16)
assert t.contains(0)
assert t.contains(1)
assert not t.contains(2)
assert not t.contains(15)
assert t.contains(16)
assert t.contains(17)
assert not t.contains(18)
assert t.remove(16)
assert t.remove(1)
assert not t.remove(1)
assert not t.remove(3)
```

Als de elementen die we toevoegen, allemaal in verschillende *buckets* terechtkomen (m.a.w. er zijn geen *hash collisions*), dan is de toevoeg-, opzoek-, en verwijdertijd constant. Ook als er slechts een beperkt aantal collisions voorkomen per bucket (bv. max 3), blijft de tijd constant.

**Oefening.** Maak een klasse `HashSet` die in staat is, niet enkel gehele getallen op te slaan, maar willekeurige Python-waarden. Gebruik hiervoor de Python-functie `hash(waarde)` die voor elke willekeurige *onwijzigbare* waarde (ongeacht of het een `int`, een `float`, een `tuple`, een `str`, of nog iets anders is, maar geen `list` want die zijn wijzigbaar) een overeenkomstig geheel getal teruggeeft.

**Oefening.** Maak klassen `LinkedListMap` en `HashMap` die, in plaats van een verzameling van waarden bij te houden, een verzameling van *associaties* bijhoudt van *sleutels* met *doelwaarden*. Elke sleutel mag maar met hoogstens één doelwaarde geassocieerd worden. Het toevoegen van een associatie (`put(sleutel, waarde)`, geeft `True` terug als er al een associatie was met die sleutel en overschrijft dan die associatie), het opvragen van de doelwaarde geassocieerd met een gegeven sleutel (`get(sleutel)`, geeft `None` terug als er geen associatie is met die sleutel), en het verwijderen van een associatie met een gegeven sleutel (`remove(sleutel)`, geeft `True` terug als er effectief een associatie was met die sleutel), moeten doorgaans in constante tijd plaatsvinden.

**Oefening.** Schrijf een C++-klasse `IntIntHashMap`, die een verzameling van associaties bijhoudt met als sleutel een geheel getal en als doelwaarde ook een geheel getal.