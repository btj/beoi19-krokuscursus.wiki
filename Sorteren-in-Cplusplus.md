# Sorteren in Cplusplus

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