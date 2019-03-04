## Aan de slag met C++

Python is een heel eenvoudige en krachtige programmeertaal, maar als het je bedoeling is de maximale rekensnelheid uit je computer te halen, is Python niet optimaal. C++ is daarvoor veel beter geschikt. Hier geven we een inleiding tot C++.

# Aan de slag met Visual Studio

In de PC-klassen van de beOI'19-krokuscursus kan je C++-programma's intikken en uitvoeren in Microsoft Visual Studio 2017.

1. Start Visual Studio op door het Windows-startmenu te openen en `Visual` in te tikken. Selecteer dan Visual Studio 2017.
2. Als Visual Studio je vraagt in te loggen, kies dan "Skip for now".
3. Als Visual Studio je vraagt welke layout je verkiest, kies dan een willekeurige layout.
4. Kies dan in het menu bovenaan: File > New > Project...
5. In het New Project-dialoogvenster: kies Visual C++ > Windows Desktop > Windows Console Application en klik dan op OK.
6. Toets dan Ctrl+F5 in. Je ziet een consolevenster met de tekst `Press any key to continue...`.
7. Druk op de Enter-toets.

Proficiat, je hebt je eerste C++-programma uitgevoerd! Dit programma doet echter helemaal niets. (De tekst `Press any key to continue...` wordt door Visual Studio zelf weergegeven nadat de uitvoering van je programma voltooid is.)

# Hello, world!

Laten we nu een klassiek `Hello, world!`-programmaatje schrijven.

Vervang de tekst van het hoofdprogramma (in de editor-tab `ConsoleApplication1.cpp`) door:
```c++
#include "stdafx.h" // Eigenaardigheid van Visual Studio
#include <iostream>
#include <vector>

using namespace std;

int main()
{
    cout << "Hello, world!" << endl;
    return 0;
}
```
Druk nu opnieuw op Ctrl+F5. In het consolevenster verschijnt nu `Hello, world!`. Dag C++!

# Hello, vectors!

Dit programmaatje laat zien hoe je in C++ met lijsten werkt. Lijsten worden in C++ typisch opgeslagen in de vorm van *vectoren*. Het type `vector<int>` is het type van vectoren die lijsten van gehele getallen kunnen opslaan.
```c++
#include "stdafx.h" // Eigenaardigheid van Visual Studio
#include <iostream>
#include <vector>

using namespace std;

int main()
{
	vector<int> xs = { 10, 20, 30, 40 };
	cout << xs.size() << endl;
	xs[1] = xs[1] + 5;
	cout << xs[0] << ", " << xs[1] << ", " << xs[2] << ", " << xs[3] << endl;
	xs.push_back(50);
	cout << xs.size() << endl;
	cout << xs[4] << endl;
	xs.clear();
	cout << xs.size() << endl;
	return 0;
}
```
(Elk programma moet beginnen met de drie `#include`-regels en de `using namespace std;`-regel; in dit document herhalen we die voortaan niet meer.)

Dit programma genereert de volgende uitvoer:
```
4
10 25 30 40
5
50
0
```
De *methode* `push_back` voegt een element toe aan het einde van de lijst. De methode `clear` maakt de lijst leeg.

## Pointers en lussen

Het programma hieronder illustreert de volgende C++-concepten:
- Je kan een *pointer* naar het element op index `i` van een vector `xs` krijgen door te schrijven `&xs[i]`. De variabele `pfirst` bevat dus een pointer naar het eerste element van de vector, oftewel het adres van het eerste element van de vector.
- Gegeven het adres `p` van een geheugenlocatie waar een getal opgeslagen is, kan je het getal zelf opvragen met `*p`.
- Je kan een nieuwe waarde `w` opslaan op een geheugenlocatie gegeven door adres `p` door te schrijven `*p = w`.
- Als de pointer `p` wijst naar het element op index `i` in een vector, kan je een pointer afleiden naar het element op index `i + j` door te schrijven `p + j`.

```c++
int main()
{
	vector<int> xs = { 10, 20, 30, 40 };
	int *pfirst = &xs[0];
	cout << *pfirst << endl; // prints 10
	int *psecond = pfirst + 1;
	cout << *psecond << endl; // prints 20
	cout << *(pfirst + 3) << endl; // prints 40

	*(pfirst + 2) = *(pfirst + 2) + 1; // replaces 30 by 31

	cout << *(pfirst + 2) << endl; // prints 31

	return 0;
}
```

Dit programma drukt verschillende sublijsten van de voorbeeldlijst af:
```c++
void print_sublist(int *first, int count) {
	for (int i = 0; i < count; i++)
		cout << first[i] << " ";
	cout << endl;
}

int main()
{
	vector<int> xs = { 10, 20, 30, 40 };
	print_sublist(&xs[1], 2); // print xs[1:3]
	print_sublist(&xs[0], 3); // print xs[0:3]
	print_sublist(&xs[3], 1); // print xs[3:4]
	return 0;
}
```
We hadden de `for`-lus ook op de volgende alternatieve manieren kunnen schrijven:
```c++
int i = 0;
while (i < count) {
    cout << first[i] << " ";
    i++;
}
```
of
```c++
int i = 0;
while (true) {
    if (!(i < count)) break;
    cout << first[i] << " ";
    i++;
}
```
Merk op dat blokken in C++ aangeduid worden door middel van accolades, in plaats van door middel van inspringing zoals in Python.

Het volgende programma drukt de elementen van de voorbeeldvector af die ofwel negatief zijn, ofwel tussen vijf (inbegrepen) en tien (inbegrepen) liggen.
```c++
int main() {
    vector<int> xs = { 10, -9, 7, 2 };
    bool first = true;
    for (int i = 0; i < xs.size(); i++) {
        if (xs[i] < 0 || 5 <= xs[i] && xs[i] <= 10) {
            if (first)
                first = false;
            else
                cout << " ";
            cout << xs[i];
        }
    }
    return 0;
}
```