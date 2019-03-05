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

# Hashtabellen

We willen een datastructuur die een verzameling van getallen opslaat, waarbij je in constante tijd kunt nagaan of een element in de tabel zit.

**Oefening.** Zie hieronder een implementatie van een hashtabel in Python. Ze bevat echter twee foutjes. Vind ze!

```python
class Hashtable:
    def __init__(self):
        self._maxFillFactor = 0.5
        self._buckets = [None] * 16
        self._size = 0

    def findBucket(self, index0, x):
        index = index0
        while self._buckets[index] != x:
            index = (index + 1) % len(self._buckets)
            if index == x:
                return None
        return index

    def computeHash(self, x):
        return x % len(self._buckets)

    def findFreeBucketFor(self, x):
        return self.findBucket(self.computeHash(x), None)

    def add(self, x):
        if self.contains(x):
            return False
        if (self._size + 1) / len(self._buckets) > self._maxFillFactor:
            self.increaseCapacity()
        index = self.findFreeBucketFor(x)
        self._size += 1
        self._buckets[index] = x
        return True

    def remove(self, x):
        index = self.findBucket(self.computeHash(x), x)
        if index == None:
            return False
        self._buckets[index] = 0
        self._size -= 1
        return True

    def contains(self, x):
        index = self.findBucket(self.computeHash(x), x)
        return index != None

    def increaseCapacity(self):
        oldBuckets = self._buckets
        self._buckets = [None] * (len(oldBuckets) * 2)
        for x in oldBuckets:
            if x != None:
                self.add(x)

t = Hashtable()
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