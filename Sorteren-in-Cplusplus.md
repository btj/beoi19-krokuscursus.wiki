# Sorteren in Cplusplus

Schrijf, voor elke functie die we vragen, ook een hoofdprogramma dat deze functie grondig uittest.

## Insertion sort

**Oefening.** Schrijf een functie
```c++
void insert(int *p, int n)
```
die het getal op adres `p` invoegt in de gesorteerde lijst van getallen op adressen `p+1`, ..., `p+n-1`. Na afloop van deze functie moet de lijst van getallen op adressen `p`,...,`p+n-1` een gesorteerde lijst zijn die alle getallen bevat die zich bij de oproep van de functie op de adressen `p`,...,`p+n-1` bevonden, en even dikwijls.

**Hint:** maak onderscheid tussen het geval `n` gelijk aan 1 en het geval `n` groter dan 1.

**Oefening.** Schrijf een functie
```c++
void insertion_sort(int *p, int n)
```
zodanig dat na afloop van deze functie, de lijst op adressen `p`,...,`p+n-1` een gesorteerde versie is van de lijst op adressen `p`,...,`p+n-1` bij oproep van de functie.

## Merge sort

**Oefening.** Schrijf een functie
```c++
void merge(int *p, int *q, int m, int n)
```
zodanig dat, als bij oproep van de functie de lijst op adressen `p`,...,`p+m-1` en de lijst op adressen `p+m`,...,`p+m+n-1` gesorteerd zijn, na afloop van de functie de lijst op adressen `q`,...,`q+m+n-1` gesorteerd is en alle elementen bevat van beide bovengenoemde lijsten, en even dikwijls.

**Oefening.** Schrijf een functie
```c++
void merge_sort(int *p, int *q, int n)
```
zodanig dat na afloop van de functie de lijst op adressen `p`,...,`p+n` een gesorteerde versie is van de lijst op dezelfde adressen bij oproep van de functie. De geheugenlocaties op adressen `q`,...,`q+n` mogen gebruikt worden als werkgeheugen. Gebruik hierbij de functie `merge`.

## Quicksort

Schrijf een functie
```c++
int partition(int *p, int n)
```
die een getal `i` teruggeeft zodanig dat, aangenomen dat de adressen `p`,...,`p+n` bij oproep van de functie de lijst L bevatten, na afloop van de functie, de lijst op adressen `p`,...,`p+i-1` de elementen van L bevat die kleiner zijn dan het laatste element van L, en de lijst op adressen `p+i`,...,`p+n-1` de elementen van L bevat die niet kleiner zijn dan het laatste element van L.

**Hint:** vind de kleinste index `j` zodat L[j] groter is dan het laatste element van L, en de grootste index `k` zodat L[k] kleiner is dan het laatste element van L.

Schrijf een functie
```c++
void quicksort(int *p, int n)
```
zodanig dat na afloop van de functie, de lijst op adressen `p`,...,`p+n-1` een gesorteerde versie is van de lijst op dezelfde adressen bij oproep van de functie. Gebruik de functie `partition`.