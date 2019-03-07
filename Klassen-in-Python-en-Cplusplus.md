# Definieer je eigen Python-types: klassen

# Datums

## Attributen, constructor

Python heeft een aantal ingebouwde types: `int`, `float`, `str`, `list`, `tuple`, enz. Stel nu echter dat een school wilt dat we een programma schrijven om de lijst van de leerlingen van de school bij te houden. Van elke leerling willen we de voornaam, de familienaam, en de geboortedatum bijhouden. Stel nu ook dat Python geen ingebouwd type van datums heeft. (Python heeft dat wel, maar dat gaan we voor deze oefening even negeren.) We kunnen een datum opslaan als bv. een tuple `(dag, maand, jaar)`, maar dan moeten we ons voortdurend herinneren wat de betekenis is van elke component van de tuple. (Als ons programma ook gebruikt wordt in Japan gaat men waarschijnlijk denken dat `(a, b, c)` betekent: jaar `a`, maand `b`, dag `c`, en in Amerika gaat men het nog anders interpreteren.) Het is veiliger als we een *naam* kunnen geven aan elke component (elk *attribuut*) van onze nieuwe soort waarde (nl. datums). Python maakt dit mogelijk met *klassen*:

```python
class Datum:
    def __init__(self, dag, maand, jaar):
        self.dag = dag
        self.maand = maand
        self.jaar = jaar

sintDatum = Datum(6, 12, 1000)
print(type(sintDatum))
print("De Sint is geboren op ", sintDatum.dag, "/", sintDatum.maand, "/", sintDatum.jaar, ".", sep="")
```

Een klassedefinitie definieert in haar *lichaam* een aantal functies; die functies noemen we de *methoden* van de klasse. De enige methode in de bovenstaande definitie van klasse `Datum` is `__init__`. Dat is een speciale methode die we de *constructor* noemen; die wordt automatisch opgeroepen door Python wanneer we een nieuwe *instantie* van de klasse maken, m.a.w. een nieuw object van de klasse `Datum`. We doen dit in het voorbeeld met de uitdrukking `Datum(6, 12, 1000)`. De argumenten van deze *instantiatie-uitdrukking* worden gebruikt als de argumenten voor de constructor.

De constructor in het bovenstaande voorbeeld initialiseert de *attributen* van het nieuwe object. Het nieuwe object zelf wordt aan de constructor meegegeven via de parameter `self`. Onderaan in het voorbeeld drukken we het type van het datum-object af (merk op dat we Python uitgebreid hebben met ons eigen type!) en lezen we de attributen van het aangemaakte `Datum`-object uit met de notatie `object.attribuut`.

## Methodes

In het voorbeeld hierboven drukken we de geboortedatum van de Sint af met slash-notatie. Dit zullen we waarschijnlijk dikwijls willen doen. Daarom is het beter deze functionaliteit af te splitsen in een aparte functie:

```python
def datumAlsString(datum):
    return str(datum.dag) + "/" + str(datum.maand) + "/" + str(datum.jaar)

sintDatum = Datum(6, 12, 1000)
print("De Sint is geboren op ", datumAlsString(sintDatum), ".", sep="")
```

Dit is al veel beter. Het is echter nog logischer als we van deze functie een *methode* van klasse `Datum` maken:

```python
class Datum:
    def __init__(self, dag, maand, jaar):
        self.dag = dag
        self.maand = maand
        self.jaar = jaar
    def alsString(self):
        return str(self.dag) + "/" + str(self.maand) + "/" + str(self.jaar)

sintDatum = Datum(6, 12, 1000)
print("De Sint is geboren op ", sintDatum.alsString(), ".", sep="")
```

We kunnen hier zelfs nog beter doen door de methode de speciale naam `__str__` te geven; dan zal Python deze methode automatisch oproepen telkens wanneer we een datum proberen te gebruiken als een string:

```python
class Datum:
    def __init__(self, dag, maand, jaar):
        self.dag = dag
        self.maand = maand
        self.jaar = jaar
    def __str__(self):
        return str(self.dag) + "/" + str(self.maand) + "/" + str(self.jaar)

sintDatum = Datum(6, 12, 1000)
print("De Sint is geboren op ", sintDatum, ".", sep="")
```

**Oefening.** Voeg een methode `datumAlsString_JapanseNotatie` toe, die de notatie `JJJJ-MM-DD` gebruikt.

**Oefening.** Definieer een klasse `Leerling` die de voornaam, de familienaam, en de geboortedatum bijhoudt. Conversie naar een string moet van de vorm `Jan Janssens (geboren 1 januari 2005)` zijn.

# ArrayList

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
for i in range(100):
    l.add(33*i)
for i in range(100):
    assert l.get(2 + i) == 33*i
```
Merk op dat de inspectoren `size` en `get` in *constante tijd* eindigen: hun uitvoeringstijd hangt niet af van het aantal elementen in de `ArrayList`. De inspector `contains` daarentegen werkt in *lineaire tijd*: haar uitvoeringstijd hangt in het slechtste geval af van het aantal elementen in de `ArrayList`.

Het verhaal is iets ingewikkelder voor de methode `add`: als de capaciteit van de `ArrayList` voldoende is, werkt ze in constante tijd. Als er echter geen plaats meer vrij is voor het nieuwe element, maakt de methode evenveel nieuwe plaatsen bij als er al zijn; dan is de looptijd dus lineair in het aantal elementen. In het slechtste geval is `add` dus lineair. 

Echter, als we kijken naar de *afgeloste* (Eng.: *amortized*) tijdscomplexiteit van `add`, dan ziet het er beter uit: als we kijken naar de totale looptijd van het achtereenvolgens toevoegen van veel elementen, dan zal die totale looptijd lineair zijn in het aantal toegevoegde elementen. Daarom spreken we van een afgelost lineaire methode.

De `ArrayList` is een voorbeeld van een *datastructuur*: een specifieke manier om gegevens op te slaan. Verschillende datastructuren verschillen o.a. in de tijdscomplexiteit van de verschillende operaties die je erop kunt uitvoeren. Bv.: er bestaan datastructuren waarvoor `contains` in constante tijd werkt. Afhankelijk van het soort gebruik dat je wil maken van de datastructuur, zal dus de ene of de andere datastructuur optimaler presteren.

# De ArrayList in C++

```c++
#include "stdafx.h" // Eigenaardigheid van Visual Studio
#include <assert.h>

class ArrayList {
	int capacity;
	int *array;
	int _size;

public:
	ArrayList() {
		capacity = 16;
		array = new int[16];
		_size = 0;
	}

	int size() { return _size; }
	int get(int index) { return array[index]; }
	int contains(int x) {
		for (int i = 0; i < _size; i++)
			if (array[i] == x)
				return true;
		return false;
	}

	void add(int x) {
		if (_size == capacity) {
			int newCapacity = capacity * 2;
			int *newArray = new int[newCapacity];
			memcpy(newArray, array, capacity * sizeof(int));
			capacity = newCapacity;
			array = newArray;
		}
		array[_size++] = x;
	}
};

int main()
{
	ArrayList *l = new ArrayList();
	assert(l->size() == 0);
	l->add(10);
	assert(l->size() == 1);
	assert(l->get(0) == 10);
	l->add(20);
	assert(l->size() == 2);
	assert(l->get(0) == 10);
	assert(l->get(1) == 20);
	for (int i = 0; i < 100; i++)
		l->add(33 * i);
	for (int i = 0; i < 100; i++)
		assert(l->get(2 + i) == 33 * i);
    return 0;
}
```