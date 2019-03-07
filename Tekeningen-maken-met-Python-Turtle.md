
Je vindt volledige documentatie over de Turtle-module [hier](https://docs.python.org/3.3/library/turtle.html) (in het Engels).

# Een vierkant tekenen

Sla het volgende programma op als `tekening.py` (NIET als `turtle.py`):
```python
from turtle import *
forward(100)
right(90)
forward(100)
right(90)
forward(100)
right(90)
forward(100)
```

# Een vierkant tekenen en vullen

```python
from turtle import *
begin_fill()
forward(100)
right(90)
forward(100)
right(90)
forward(100)
right(90)
forward(100)
end_fill()
```

# Een vierkant tekenen in het rood en vullen in het geel

```python
from turtle import *
color('red', 'yellow')
begin_fill()
forward(100)
right(90)
forward(100)
right(90)
forward(100)
right(90)
forward(100)
end_fill()
```

# Twee vierkanten tekenen

```python
from turtle import *
color('red', 'yellow')

begin_fill()
forward(100)
right(90)
forward(100)
right(90)
forward(100)
right(90)
forward(100)
end_fill()

left(90)

begin_fill()
forward(100)
right(90)
forward(100)
right(90)
forward(100)
right(90)
forward(100)
end_fill()
```

# Twee vierkanten op enige afstand van elkaar

```python
from turtle import *
color('red', 'yellow')

begin_fill()
forward(100)
right(90)
forward(100)
right(90)
forward(100)
right(90)
forward(100)
end_fill()

left(90)
up()    # Hef de pen op; stop met tekenen.
forward(100)
down()  # Zet de pen neer; begin weer te tekenen.

begin_fill()
forward(100)
right(90)
forward(100)
right(90)
forward(100)
right(90)
forward(100)
end_fill()
```

# Een ster tekenen

```python
from turtle import *
color('red', 'yellow')
begin_fill()
for i in range(36):
    forward(200)
    left(170)
end_fill()
done()
```

# Oefeningen

**Oefening.** Teken een rechthoek van 100 breed en 200 hoog, in het blauw (`blue`) en vul hem met groen (`green`).

**Oefening.** Teken een L-vorm, 200 hoog, 100 breed, en 10 dik.

**Oefening.** Lees een getal *N* in van de invoer, en teken *N* L-vormen, telkens 5 naar rechts en 5 naar boven verschoven.

**Oefening.** Teken een ster met vier armen, één in elke windrichting, in het geel (`yellow`), en vul op in het geel. Gebruik `goto(x, y)`; deze opdracht beweegt de schildpad naar een gegeven positie op het scherm. (Het centrum van het scherm is (0, 0).

**Oefening.** Teken een vierkant van 100 op 100, met daarin, in elke hoek, een vierkant van 35 op 35, op een afstand 10 van de rand van het grote vierkant en een afstand 10 van elkaar.

**Oefening.** Lees een getal *N* in van de invoer, en teken een vierkant-fractaal van diepte *N*. Een vierkant-fractaal van diepte 0 is gewoon een vierkant. Een vierkant-fractaal van diepte *M*+1 is een vierkant, met daarin in elke hoek een vierkant-fractaal van diepte *M*. In de vorige oefening tekende je een vierkant-fractaal van diepte 1.

**Oefening.** Lees een getal *N* in van de invoer, en teken een boom van hoogte 200 en diepte *N* op positie (0, 0). Een boom van hoogte *H* en diepte 0 op positiei (*x*, *y*) is een cirkel met straal *H*/10 en centrum (*x*, *y*), gevuld met groen. (Gebruik `circle(straal)`.) Een boom van hoogte *H* en diepte *M*+1 op positie (*x*, *y*) heeft een linkerkind op positie (*x* - *H*/4, *y* + *H*/2) en een rechterkind op positie (*x* + *H*/4, *y* + *H*/2). Teken voor elk kind een tak van de positie van de boom naar de positie van het kind, in het bruin (`brown`), en een boom van hoogte *H*/2 en diepte *M* op de positie van het kind.

**Oefening.** Teken een spiraal.

**Oefening.** Lees een getal *N* in, en teken een [Koch-kromme](https://nl.wikipedia.org/wiki/Koch-kromme) van diepte *N* vertrekkend op (-200, 0) in richting 0 met grootte 400. Een Koch-kromme van diepte 0 vertrekkend op (*x*, *y*) in richting *R* met grootte *G* is gewoon een rechte lijn vertrekkend op (*x*, *y*) in richting *R* (gebruik `setheading(hoek)`) met lengte *G*. Een Koch-kromme van diepte *M*+1 vertrekkend op (*x*, *y*) in richting *R* met grootte *G* bestaat uit vier Koch-krommen van diepte *M* en grootte *G*/3, achtereenvolgens te tekenen:
1. De eerste vertrekt van (*x*, *y*) en gaat in richting *R*
2. De tweede vertrekt waar de eerste aankomt, en gaat in richting *R*+60
3. De derde vertrekt waar de tweede aankomt, en gaat in richting *R*-60 (en maakt dus een hoek van -120 graden ten opzichte van de tweede)
4. De vierde vertrekt waar de derde aankomt, en gaat in richting *R* (en maakt dus een hoek van +60 graden ten opzichte van de derde)

**Oefening.** Lees een getal *N* in, en teken een Koch-sneeuwvlok van diepte *N*. Dat is een gelijkzijdige driehoek waarvan elke zijde een Koch-kromme is van diepte *N*.