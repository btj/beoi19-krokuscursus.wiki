# Gelinkte lijst

Een *gelinkte lijst* laat toe in constante tijd een element vooraan de lijst toe te voegen, én in constante tijd een element vooraan de lijst te verwijderen. Het is dus vanuit dit oogpunt een ideale structuur om een *stapel* te implementeren:

```
class LinkedListNode:
    def __init__(self, value, next):
        self.value = value
        self.next = next

class LinkedListStack:
    def __init__(self):
        self._head = None
    def push(self, x):
        self._head = LinkedListNode(x, self._head)
    def pop(self): # Verwacht een niet-lege stapel
        head = self._head
        self._head = head.next
        return head.value

s = LinkedListStack()
s.push(10)
s.push(20)
assert s.pop() == 20
assert s.pop() == 10
```
De meeste andere operaties op een gelinkte lijst zijn echter lineair.

**Oefening.** Voeg een methode toe de grootte van de stapel (= het aantal elementen) teruggeeft.

**Oefening.** Voeg een methode toe die het element op een gegeven index teruggeeft.

**Oefening.** Voeg een methode toe die een element toevoegt achteraan de lijst.

**Oefening.** Voeg een methode toe die een element toevoegt op een gegeven index.

**Oefening.** Voeg een methode toe die een element verwijdert op een gegeven index.