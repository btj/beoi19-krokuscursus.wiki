# Enkel gelinkte lijst

Een *enkel gelinkte lijst* laat toe in constante tijd een element vooraan de lijst toe te voegen, én in constante tijd een element vooraan de lijst te verwijderen. Het is dus vanuit dit oogpunt een ideale structuur om een *stapel* te implementeren:

```Python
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

# Wachtrij als enkel gelinkte lijst

Bij een *wachtrij* moet zowel het achteraan toevoegen als het vooraan verwijderen zo performant mogelijk zijn. Onze `LinkedListStack` is hiervoor dus niet erg geschikt. We kunnen een efficiënte implementatie krijgen als we een verwijzing naar de laatste knoop bijhouden. Voor de eenvoud zorgen we dat er altijd een laatste knoop is, door een extra knoop in de lijst te houden, waarvan de waarde niet telt als element van de wachtrij:

```python
class LinkedListNode:
    def __init__(self, value, next):
        self.value = value
        self.next = next

class LinkedListQueue:
    def __init__(self):
        node = LinkedListNode(None, None)
        self._first = node
        self._last = node
    def enqueue(self, x):
        last = self._last
        last.value = x
        next = LinkedListNode(None, None)
        last.next = next
        self._last = next
    def dequeue(self):
        first = self._first
        if first is self._last:
            return None
        self._first = first.next
        return first.value

q = LinkedListQueue()
q.enqueue(50)
q.enqueue(60)
assert q.dequeue() == 50
assert q.dequeue() == 60
```

**Oefening.** Implementeer deze datastructuur in C++.

De oplossing is hieronder gegeven; er zitten echter twee foutjes in.
```c++
#include <assert.h>

struct LinkedListNode {
    int value;
    LinkedListNode *next;
    LinkedListNode(int value, LinkedListNode *next) : value(value), next(next) {}
};

class LinkedListQueue {
    LinkedListNode *first;
    LinkedListNode *last;
public:
    LinkedListQueue() {
        LinkedListNode *node = new LinkedListNode(0, 0);
        first = node;
        last = node;
    }

    void enqueue(int x) {
        LinkedListNode *next = new LinkedListNode(0, 0);
        last->value = x;
        last->next = next;
        last = next;
    }

    bool dequeue(int *x) {
        LinkedListNode *first = this->first;
        if (first == this->last)
            return false;
        *x = first->next;
        this->first = first->value;
        delete first;
        return true;
    }
};

int main()
{
    LinkedListQueue *q = new LinkedListQueue();
    q->enqueue(10);
    q->enqueue(20);
    int x;
    assert(q->dequeue(&x) && x == 10);
    assert(q->dequeue(&x) && x == 20);
    assert(!q->dequeue(&x));
    return 0;
}
```

# Dubbel gelinkte lijst

In een *dubbel gelinkte lijst* heeft elke *knoop* (Eng.: *node*) een verwijzing naar de volgende *én* de vorige knoop. Dat laat toe

