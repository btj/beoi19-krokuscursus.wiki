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

**Oefening.** Definieer een functie `insert(x, xs)` die een gegeven getal `x` invoegt in een gesorteerde lijst `xs`, zodanig dat de lijst gesorteerd blijft.

**Oefening.** Gebruik de functie `insert` om een functie `insertionSorted(ys)` te definiëren die, gegeven een ongesorteerde lijst `ys`, een gesorteerde versie van deze lijst teruggeeft als resultaatwaarde.

**Oefening.** Gebruik de functie `insertionSorted` om een functie `insertionSort(zs)` te definiëren die, gegeven een ongesorteerde lijst `zs`, deze lijst sorteert, en niets teruggeeft als resultaatwaarde.

**Oefening.** Hoeveel uitvoeringsstappen heeft `insert` in het slechtste geval nodig om een element in te voegen in een lijst van lengte *N*? Wat is het verloop van de functie die gegeven *N* het aantal uitvoeringsstappen geeft dat `insert` in het slechtste geval nodig heeft om een getal in een lijst van lengte *N* in te voegen? Is dat een lineaire functie? (Dat betekent: kan je ze schrijven als `A*N + B`?)

**Oefening.** Hoeveel uitvoeringsstappen heeft `insertionSorted` in het slechtste geval nodig om een lijst van lengte *N* te sorteren? Is dat een lineaire functie? Of een kwadratische? (Dat betekent: je kan ze schrijven als `A*N^2 + B*N + C`.)

## Merge sort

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

**Oefening.** Gebruik de functie `merge` om een functie `mergeSort(xs)` te definiëren die, gegeven een ongesorteerde lijst `xs`, een gesorteerde versie van deze lijst teruggeeft.

**Hints:**
- Maak onderscheid tussen een lijst met minder dan twee elementen, en een lijst met twee of meer elementen.
- `mergeSort` zal zichzelf recursief moeten oproepen.