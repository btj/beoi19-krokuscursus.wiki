Zoekbomen zijn een ideale datastructuur als we een verzameling in gesorteerde volgorde willen opslaan. Een zoekboom bestaat uit een aantal *knopen*. Elke boom heeft één *wortelknoop*, en elke knoop heeft nul of meer *kindknopen*. Een *bladknoop* is een knoop zonder kindknopen. Een *pad* van een boom is een lijst van knopen, beginnend bij de wortelknoop, waarbij elke volgende knoop in de lijst een kindknoop is van haar voorganger. De *diepte* van een boom is de lengte van het langste pad van de wortelknoop naar een bladknoop.

Het toevoegen, opzoeken, en verwijderen van elementen in een zoekboom vereist een aantal uitvoeringsstappen dat lineair is in de **hoogte** van de boom. Aangezien het aantal elementen in een boom *exponentieel* kan zijn in de hoogte van de boom (bijvoorbeeld: een volle *binaire* boom van hoogte *N* heeft 2^*N* elementen) is dit zeer efficiënt: je hebt slechts ongeveer tweemaal zoveel tijd nodig om een element op te zoeken in een boom van hoogte 10 (in het geval dat het een volle binaire boom is telt zo'n boom 1024 elementen) als in een boom van hoogte 5 (als het een volle binaire boom is: 32 elementen). Vergelijk dit met een lineaire datastructuur (bv. een gelinkte lijst): daar heb je voor een opzoeking in een lijst van 1024 elementen in het slechtste geval 32 keer zoveel tijd nodig als in een lijst van 32 elementen.

Een zoekboom-algoritme is *gebalanceerd* als er een constante *C* bestaat zodanig dat de hoogte van de boom nooit groter wordt dan *C* keer de logaritme van het aantal elementen. Met andere woorden, als er een constante *C'* bestaat zodanig dat het aantal elementen van de boom nooit kleiner wordt dan *C'* * 2^*H*, waarbij *H* de hoogte is van de boom.

Er bestaan spijtig genoeg (voor zover ik weet) geen heel eenvoudige gebalanceerde zoekboom-algoritmes. Het vereist nu eenmaal nogal wat complexiteit om te zorgen dat de boom in balans blijft.

Ziehier het voorbeeld van een [2-3-boom](https://en.wikipedia.org/wiki/2%E2%80%933_tree):
```python
# Het toevoegen van een element aan een deelboom zorgde voor een verandering van de klasse van de deelboom (nl. TwoNode naar ThreeNode)
class AddResult_1Node:
    def __init__(self, node):
        self.node = node

# Het toevoegen van een element aan een deelboom zorgde ervoor dat de deelboom opgesplitst moest worden in twee deelbomen
class AddResult_2Nodes:
    def __init__(self, left, maxLeft, right):
        self.left = left
        self.maxLeft = maxLeft
        self.right = right

# Het verwijderen van een element uit een deelboom zorgde voor een verandering van de klasse van de deelboom (nl. ThreeNode naar TwoNode)
class RemoveResult_1Node:
    def __init__(self, node):
        self.node = node

# Het verwijderen van een element uit een deelboom zorgde ervoor dat de deelboom leeg werd
class RemoveResult_EmptySubtree:
    def __init__(self):
        pass

# Het verwijderen van een element uit een deelboom zorgde ervoor dat de deelboom nog slechts één kind had
class RemoveResult_UnderfullSubtree:
    def __init__(self, subsubtree):
        self.subsubtree = subsubtree

class LeafNode:
    def __init__(self, value):
        self.value = value
    def diepte(self):
        return 0
    def contains(self, x):
        return x == self.value
    def add(self, x):
        if x == self.value:
            return False
        elif x < self.value:
            return AddResult_2Nodes(LeafNode(x), x, self)
        else:
            return AddResult_2Nodes(self, self.value, LeafNode(x))
    def remove(self, x):
        if x == self.value:
            return RemoveResult_EmptySubtree()
        else:
            return False

class TwoNode:
    def __init__(self, left, maxLeft, right):
        self.left = left
        self.maxLeft = maxLeft
        self.right = right
    def diepte(self):
        childDiepte = self.left.diepte()
        assert childDiepte == self.right.diepte()
        return childDiepte + 1
    def contains(self, x):
        if x <= self.maxLeft:
            return self.left.contains(x)
        else:
            return self.right.contains(x)
    def add(self, x):
        if x <= self.maxLeft:
            result = self.left.add(x)
            if isinstance(result, AddResult_1Node):
                self.left = result.node
                return True
            elif isinstance(result, AddResult_2Nodes):
                return AddResult_1Node(ThreeNode(result.left, result.maxLeft, result.right, self.maxLeft, self.right))
            else:
                return result
        else:
            result = self.right.add(x)
            if isinstance(result, AddResult_1Node):
                self.right = result.node
                return True
            elif isinstance(result, AddResult_2Nodes):
                return AddResult_1Node(ThreeNode(self.left, self.maxLeft, result.left, result.maxLeft, result.right))
            else:
                return result
    def remove(self, x):
        if x <= self.maxLeft:
            result = self.left.remove(x)
            if isinstance(result, RemoveResult_EmptySubtree):
                return RemoveResult_UnderfullSubtree(self.right)
            elif isinstance(result, RemoveResult_UnderfullSubtree):
                if isinstance(self.right, TwoNode):
                    return RemoveResult_UnderfullSubtree(ThreeNode(result.subsubtree, self.maxLeft, self.right.left, self.maxLeft, self.right.right))
                else:
                    self.left = TwoNode(result.subsubtree, self.maxLeft, self.right.left)
                    self.maxLeft = self.right.maxLeft
                    self.right = TwoNode(self.right.middle, self.right.maxMiddle, self.right.right)
                    return True
            elif isintance(result, RemoveResult_1Node):
                self.left = result.node
                return True
            else:
                return result
        else:
            result = self.right.remove(x)
            if isinstance(result, RemoveResult_EmptySubtree):
                return RemoveResult_UnderfullSubtree(self.left)
            elif isinstance(result, RemoveResult_UnderfullSubtree):
                if isinstance(self.left, TwoNode):
                    return RemoveResult_UnderfullSubtree(ThreeNode(self.left.left, self.left.maxLeft, self.left.right, self.maxLeft, result.subsubtree))
                else:
                    self.right = TwoNode(self.left.right, self.maxLeft, result.subsubtree)
                    self.maxLeft = self.left.maxMiddle
                    self.left = TwoNode(self.left.left, self.left.maxLeft, self.left.middle)
                    return True
            elif isinstance(result, RemoveResult_1Node):
                self.right = result.node
                return True
            else:
                return result

class ThreeNode:
    def __init__(self, left, maxLeft, middle, maxMiddle, right):
        self.left = left
        self.maxLeft = maxLeft
        self.middle = middle
        self.maxMiddle = maxMiddle
        self.right = right
    def diepte(self):
        childDiepte = self.left.diepte()
        assert childDiepte == self.middle.diepte()
        assert childDiepte == self.right.diepte()
        return childDiepte + 1
    def contains(self, x):
        if x <= self.maxLeft:
            return self.left.contains(x)
        elif x <= self.maxMiddle:
            return self.middle.contains(x)
        else:
            return self.right.contains(x)
    def add(self, x):
        if x <= self.maxLeft:
            result = self.left.add(x)
            if isinstance(result, AddResult_1Node):
                self.left = result.node
                return True
            elif isinstance(result, AddResult_2Nodes):
                return AddResult_2Nodes(TwoNode(result.left, result.maxLeft, result.right), self.maxLeft, TwoNode(self.middle, self.maxMiddle, self.right))
            else:
                return result
        elif x <= self.maxMiddle:
            result = self.middle.add(x)
            if isinstance(result, AddResult_1Node):
                self.middle = result.node
                return True
            elif isinstance(result, AddResult_2Nodes):
                return AddResult_2Nodes(TwoNode(self.left, self.maxLeft, result.left), result.maxLeft, TwoNode(result.right, self.maxMiddle, self.right))
            else:
                return result
        else:
            result = self.right.add(x)
            if isinstance(result, AddResult_1Node):
                self.right = result.node
                return True
            elif isinstance(result, AddResult_2Nodes):
                return AddResult_2Nodes(TwoNode(self.left, self.maxLeft, self.middle), self.maxMiddle, TwoNode(result.left, result.maxLeft, result.right))
            else:
                return result
    def remove(self, x):
        if x <= self.maxLeft:
            result = self.left.remove(x)
            if isinstance(result, RemoveResult_EmptySubtree):
                return RemoveResult_1Node(TwoNode(self.middle, self.middleMax, self.right))
            elif isinstance(result, RemoveResult_UnderfullSubtree):
                if isinstance(self.middle, TwoNode):
                    return RemoveResult_1Node(TwoNode(ThreeNode(result.subsubtree, self.maxLeft, self.middle.left, self.middle.maxLeft, self.middle.right), self.maxMiddle, self.right))
                else:
                    self.left = TwoNode(result.subsubtree, self.maxLeft, self.middle.left)
                    self.maxLeft = self.middle.leftMax
                    self.middle = TwoNode(self.middle.middle, self.maxMiddle, self.middle.right)
                    return True
            elif isinstance(result, RemoveResult_1Node):
                self.left = result.node
            else:
                return result
        elif x <= self.maxMiddle:
            result = self.middle.remove(x)
            if isinstance(result, RemoveResult_EmptySubtree):
                return RemoveResult_1Node(TwoNode(self.left, self.maxLeft, self.right))
            elif isinstance(result, RemoveResult_UnderfullSubtree):
                if isinstance(self.right, TwoNode):
                    return RemoveResult_1Node(TwoNode(self.left, self.maxLeft, ThreeNode(result.subsubtree, self.maxMiddle, self.right.left, self.right.maxLeft, self.right.right)))
                else:
                    self.middle = TwoNode(result.subsubtree, self.maxMiddle, self.right.left)
                    self.maxMiddle = self.right.maxLeft
                    self.right = TwoNode(self.right.middle, self.right.maxMiddle, self.right.right)
                    return True
            elif isinstance(result, RemoveResult_1Node):
                self.middle = result.node
                return True
            else:
                return result
        else:
            result = self.right.remove(x)
            if isinstance(result, RemoveResult_EmptySubtree):
                return RemoveResult_1Node(TwoNode(self.left, self.maxLeft, self.middle))
            elif isinstance(result, RemoveResult_UnderfullSubtree):
                if isinstance(self.middle, TwoNode):
                    return RemoveResult_1Node(TwoNode(self.left, self.maxLeft, ThreeNode(self.middle.left, self.middle.maxLeft, self.middle.right, self.maxMiddle, result.subsubtree)))
                else:
                    self.right = TwoNode(self.middle.right, self.maxMiddle, result.subsubtree)
                    self.maxMiddle = self.middle.maxMiddle
                    self.middle = TwoNode(self.middle.left, self.middle.maxLeft, self.middle.middle)
                    return True
            elif isinstance(result, RemoveResult_1Node):
                self.right = result.node
                return True
            else:
                return result

class TwoThreeTree:
    def __init__(self):
        self.root = None
    def diepte(self):
        if self.root == None:
            return 0
        else:
            return self.root.diepte() + 1
    def contains(self, x):
        return self.root != None and self.root.contains(x)
    def add(self, x):
        if self.root == None:
            self.root = LeafNode(x)
            return True
        else:
            result = self.root.add(x)
            if isinstance(result, AddResult_1Node):
                self.root = result.node
                return True
            elif isinstance(result, AddResult_2Nodes):
                self.root = TwoNode(result.left, result.maxLeft, result.right)
                return True
            else:
                return result
    def remove(self, x):
        if self.root == None:
            return False
        else:
            result = self.root.remove(x)
            if isinstance(result, RemoveResult_1Node):
                self.root = result.node
                return True
            elif isinstance(result, RemoveResult_EmptySubtree):
                self.root = None
                return True
            elif isinstance(result, RemoveResult_UnderfullSubtree):
                self.root = result.subsubtree
                return True
            else:
                return result

t = TwoThreeTree()
print(t.diepte())
assert t.add(10)
print(t.diepte())
assert t.add(20)
print(t.diepte())
assert t.add(15)
print(t.diepte())
assert not t.add(20)
print(t.diepte())
assert t.add(5)
print(t.diepte())
assert t.add(25)
print(t.diepte())
assert not t.add(10)
print(t.diepte())
assert t.contains(5)
print(t.diepte())
assert t.contains(10)
print(t.diepte())
assert not t.contains(30)
print(t.diepte())
assert not t.contains(17)
print(t.diepte())
assert t.contains(15)
print(t.diepte())
assert t.contains(20)
print(t.diepte())
assert t.contains(25)
print(t.diepte())
assert t.remove(5)
print(t.diepte())
assert t.remove(15)
print(t.diepte())
assert t.remove(25)
print(t.diepte())
assert t.remove(10)
print(t.diepte())
assert not t.remove(5)
print(t.diepte())
assert t.remove(20)
print(t.diepte())
assert not t.remove(20)
print(t.diepte())
assert not t.remove(25)
print(t.diepte())
```
Een 2-3-boom is ofwel leeg, ofwel een 2-3-deelboom. Een 2-3-deelboom is:
- ofwel een bladknoop (*leaf node*) (klasse `LeafNode`),
- ofwel een 2-knoop (klasse `TwoNode`). Die heeft twee kinderen, die elk 2-3-deelbomen zijn van dezelfde diepte,
- ofwel een 3-knoop (klasse `ThreeNode`). Die heeft drie kinderen, die elk 2-3-deelbomen zijn van dezelfde diepte.

Elke 2-3-boom van diepte *N* bevat dus minstens 2^N bladknopen. Aangezien elke bladknoop één element bevat (en enkel de bladknopen elementen bevatten) volgt daaruit dat het aantal elementen exponentieel is in de hoogte, en de hoogte (en dus de uitvoeringstijd van de belangrijkste operaties) logaritmisch is in het aantal elementen.

Zie ook [https://pages.cs.wisc.edu/~deppeler/cs400/readings/23Trees/](hier).

**Oefening.** Voeg een methode `size()` toe aan klasse `TwoThreeTree`, die het aantal elementen (= het aantal `LeafNode`s) in de boom teruggeeft.

**Hint.** Voeg ook een methode `size()` toe aan de klassen `LeafNode`, `TwoNode`, en `ThreeNode`. Bereken de grootte van een knoop aan de hand van de groottes van haar kinderen.

**Oefening.** Voeg methodes `getFirst()` en `getLast()` toe aan klasse `TwoThreeTree`, die het kleinste, resp. het grootste element van de verzameling teruggeven.

**Oefening.** Voeg een methode `asList()` toe, die een lijst teruggeeft met de elementen van de boom, van klein naar groot.

**Hint.** Een eenvoudige aanpak hiervoor is dat je deze methode ook toevoegt aan de klassen `LeafNode`, `TwoNode`, en `ThreeNode`, en dat je de lijst van de elementen van een knoop berekent als de concatenatie van de lijsten van de elementen van de kinderen. Dit zorgt er echter voor dat de elementen *H* keer gekopieerd moeten worden van de ene lijst naar de andere (concatenatie van twee lijsten betekent immers: het aanmaken van een derde lijst en het kopiëren van de elementen van de eerste twee lijsten naar de derde lijst), waarbij *H* de hoogte is van de boom, en resulteert dus in een aantal uitvoeringsstappen dat proportioneel is aan N * H, waarbij N het aantal elementen is. Een efficiëntere aanpak is dat je een methode `addElementsTo(xs)` toevoegt aan de klassen `LeafNode`, `TwoNode`, en `ThreeNode`, die de elementen van de deelboom toevoegt (met `append`) aan de gegeven lijst `xs`.

**Oefening.** De klasse `TwoThreeTree` houdt een verzameling van elementen bij. Definieer een klasse `TwoThreeTreeMap` die een verzameling van associaties bijhoudt van sleutels met doelwaarden, gesorteerd op de sleutel. De methodes `put(sleutel, doelwaarde)`, `contains(sleutel)`, en `get(sleutel)` moeten draaien in een aantal uitvoeringsstappen dat lineair is in de hoogte van de boom (en dus logaritmisch in het aantal associaties).