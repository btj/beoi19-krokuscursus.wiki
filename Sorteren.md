**Opmerking:** Gebruik de [Python Visualiser](https://cscircles.cemc.uwaterloo.ca/visualize) om de uitvoering van je programma te visualiseren, en/of voeg `print`-opdrachten in op strategische plaatsen om inzicht te krijgen in de werking van je programma.

**Belangrijk:** Schrijf, voor elke functie die we vragen, ook een hoofdprogramma dat deze functie grondig uittest.

# Machten van twee

We noteren "A tot de macht B" als A^B. We noemen dit *machtsverheffing*.

We definiëren machtsverheffing als volgt:
- A^0 is gelijk aan 1.
- A^(K + 1) is gelijk aan A * A^K.

Bijvoorbeeld:
- 2^0 = 1
- 2^1 = 2*1 = 2
- 2^2 = 2*2 = 4
- 2^3 = 2*4 = 8
- 2^4 = 2*8 = 16
- 2^5 = 2*16 = 32
- 2^6 = 2*32 = 64
- 2^7 = 2*64 = 128
- 2^8 = 2*128 = 256

**Oefening.** Definieer een functie `macht(x, y)` die `x` tot de macht `y` uitrekent.

**Hints:**
- Maak onderscheid tussen het geval `y == 0` en het geval `y > 0`.
- De functie zal zichzelf recursief moeten oproepen.

# Binair zoeken

**Oefening.** Definieer een Python-functie `zoek(x, xs)` die, gegeven een getal `x` en een gesorteerde lijst `xs`, de index `i` teruggeeft waarvoor geldt dat alle elementen van `xs` op indices kleiner dan `i` kleiner zijn dan `x`, en alle elementen van `xs` op indices niet kleiner dan `i` niet kleiner zijn dan `x`. De resultaatwaarde mag gelijk zijn aan het aantal elementen van `xs` (ook al is dit geen geldige index).

Wat is het aantal uitvoeringsstappen dat jouw versie van `zoek` in het slechtste geval nodig heeft om een getal te zoeken in een lijst van lengte 2^*N* (twee tot de macht *N*)? Is het aantal uitvoeringsstappen een lineaire functie van *N*? (Dat betekent dat je ze kan schrijven als A*N + B.) Of een exponentiële? (Dat betekent min of meer dat ze een term van de vorm A^N bevat, met A groter dan één.)

Stel: we hebben een functie f(N) = g(2^N), en f is lineair. Dan noemen we g een *logaritmische functie*. Dit is een zeer langzaam stijgende functie. Als het aantal uitvoeringsstappen van een algoritme logaritmisch is in de grootte van de invoer, dan is dit een zeer efficiënt algoritme. Zo'n algoritme heeft dus slechts ongeveer twee keer zoveel uitvoeringsstappen nodig voor een invoer van grootte 256 (= 2^8) als voor een invoer van grootte 16 (= 2^4).

Als jouw `zoek`-functie eenvoudigweg de gegeven lijst doorloopt, dan heeft ze in het slechtste geval een aantal uitvoeringsstappen nodig dat je kan schrijven als A*2^N, voor een lijst met lengte 2^N. Dat is dus een exponentieel aantal uitvoeringsstappen in N (en een lineair aantal in 2^N, de lengte van de lijst).

**Oefening.** Er bestaat een logaritmische versie van `zoek`. Die heeft in het slechtste geval dus slechts ongeveer twee keer zoveel uitvoeringsstappen nodig om een element te zoeken in een lijst van lengte 256 (= 2^8) als in een lijst van lengte 16 (= 2^4). Zoek deze versie.

Meet de performantie van je algoritmes. Zie [[Performantie meten in Python]].

# Sorteren: het idee

**Oefening.** Definieer een Python-functie `sorteer` die een lijst van getallen als argument neemt, en deze getallen sorteert van klein naar groot.

Bijvoorbeeld:
```python
xs = [3,4,1,2]
sorteer(xs)
print(xs)
```
moet afdrukken
```
[1,2,3,4]
```

Weet je niet hoe je hieraan zou beginnen? Zie dan hieronder.

# Sorteeralgoritmes

Er zijn verschillende aanpakken of *algoritmes* die je kunt volgen om een lijst van getallen te sorteren. Hieronder behandelen we de meest bekende.

## Insertion sort

**Oefening.** Definieer een functie `insert(x, xs)` die een gegeven getal `x` invoegt in een gesorteerde lijst `xs`, zodanig dat de lijst gesorteerd blijft. Gebruik hiervoor de notatie `xs[i:i] = [x]` om het element `x` in te voegen op positie `i`.

Bijvoorbeeld,
```python
xs = [3,6,9]
insert(7, xs)
print(xs)
```
moet afdrukken
```
[3, 6, 7, 9]
```

Schrijf voor elke functie die we vragen een grondige *testsuite*. Bijvoorbeeld:
```python
def testInsert(x, xs0, verwacht):
    xs = xs0[:]
    insert(x, xs)
    print("insert(", x, ", ", xs0, ") => ", xs, ": ", sep="", end="")
    if xs == verwacht:
        print("OK")
    else:
        print("FOUT")

testInsert(3, [], [3])
testInsert(3, [1,2,3], [1,2,3,3])
testInsert(0, [1,2,3], [0,1,2,3])
testInsert(4, [1,2,3], [1,2,3,4])
```
moet afdrukken
```
insert(3, []) => [3]: OK
insert(3, [1, 2, 3]) => [1, 2, 3, 3]: OK
insert(0, [1, 2, 3]) => [0, 1, 2, 3]: OK
insert(4, [1, 2, 3]) => [1, 2, 3, 4]: OK
```
**Oefening.** Gebruik de functie `insert` om een functie `insertionSorted(ys)` te definiëren die, gegeven een ongesorteerde lijst `ys`, een gesorteerde versie van deze lijst teruggeeft als resultaatwaarde.

**Oefening.** Gebruik de functie `insertionSorted` om een functie `insertionSort(zs)` te definiëren die, gegeven een ongesorteerde lijst `zs`, deze lijst sorteert, en niets teruggeeft als resultaatwaarde.

**Oefening.** Hoeveel uitvoeringsstappen heeft `insert` in het slechtste geval nodig om een element in te voegen in een lijst van lengte *N*? Wat is het verloop van de functie die gegeven *N* het aantal uitvoeringsstappen geeft dat `insert` in het slechtste geval nodig heeft om een getal in een lijst van lengte *N* in te voegen? Is dat een lineaire functie? (Dat betekent: kan je ze schrijven als `A*N + B`?)

**Oefening.** Hoeveel uitvoeringsstappen heeft `insertionSorted` in het slechtste geval nodig om een lijst van lengte *N* te sorteren? Is dat een lineaire functie? Of een kwadratische? (Dat betekent: je kan ze schrijven als `A*N^2 + B*N + C`.)

## Merge sort

**Oefening.** Schrijf een functie `splits(xs)` die, gegeven een ongesorteerde lijst `xs`, een tuple teruggeeft met twee ongesorteerde lijsten die samen alle elementen van `xs` bevatten (en even dikwijls), en die allebei ongeveer even lang zijn.

**Oefening.** Schrijf een functie `merge(xs, ys)` die, gegeven twee gesorteerde lijsten `xs` en `ys`, een gesorteerde lijst teruggeeft met daarin alle elementen van `xs` en `ys`.

Bijvoorbeeld:
```python
print(merge([1,3,5], [2,4,6]))
print(merge([1,2,5,6], [3,4,7,8]))
print(merge([3,4,7,8], [1,2,5,6]))
```
moet afdrukken
```
[1,2,3,4,5,6]
[1,2,3,4,5,6,7,8]
[1,2,3,4,5,6,7,8]
```

**Oefening.** Gebruik de functies `splits` en `merge` om een functie `mergeSort(xs)` te definiëren die, gegeven een ongesorteerde lijst `xs`, een gesorteerde versie van deze lijst teruggeeft.

**Hints:**
- Maak onderscheid tussen een lijst met minder dan twee elementen, en een lijst met twee of meer elementen.
- `mergeSort` zal zichzelf recursief moeten oproepen.

**Oefening.** Hoeveel uitvoeringsstappen zal `mergeSort` in het slechtste geval nodig hebben om een lijst van lengte 2^*N* (twee tot de macht *N*) te sorteren? Wat is het verloop van het aantal uitvoeringsstappen als functie van *N*?

## Quicksort

**Oefening.** Schrijf een functie `splitsOp(x, xs)` die, gegeven een getal `x` en een lijst `xs`, een tuple `(ys, zs)` met twee lijsten teruggeeft waarbij `ys` de elementen van `xs` zijn die kleiner zijn dan `x`, en `zs` de elementen van `xs` zijn die niet kleiner zijn dan `x`.

**Oefening.** Schrijf met behulp van de functie `splitsOp` een functie `quicksort(xs)` die de gesorteerde versie van een gegeven lijst teruggeeft.

**Hints:**
- Maak onderscheid tussen een lijst van minder dan twee elementen en een lijst van twee of meer elementen.
- De functie `quicksort` zal zichzelf recursief op moeten roepen.