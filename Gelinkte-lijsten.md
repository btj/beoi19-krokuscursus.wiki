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

**Hint.** De laatste drie oefeningen zijn eenvoudiger als je de klasse aanpast zodat er vooraan de knopenketen altijd een *dummy*-knoop zit, waarvan de waarde niet meetelt.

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

De oplossing is hieronder gegeven; er zitten echter twee foutjes in. Vind ze!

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

In een *dubbel gelinkte lijst* heeft elke *knoop* (Eng.: *node*) een verwijzing naar de volgende *én* de vorige knoop. Dat laat toe efficiënt een gegeven knoop te verwijderen.

**Oefening.** Ziehier een implementatie in Python. Er zitten wel twee foutjes in. Vind ze!

```python
class DLLNode:
    def __init__(self, prev, value, next):
        self.prev = prev
        self.value = value
        self.next = next

    def getAfterAt(self, index):
        node = self.next
        for i in range(index):
            node = node.next
        return node

    def remove(self):
        self.prev.next = self.prev
        self.next.prev = self.next
        self.next = None
        self.prev = None
        return self.value

    def insertAfter(self, x):
        node = DLLNode(self, x, self.next)
        node.prev.next = node
        node.next.prev = node
        return node

    def insertBefore(self, x):
        return self.prev.insertAfter(x)

class DoublyLinkedList:
    def __init__(self):
        self.first = DLLNode(None, None, None)
        self.first.next = self.first
        self.first.prev = self.first

    def size(self):
        n = 0
        node = self.first.next
        while node is not self.first:
            n += 1
            node = node.next
        return n

    def getNode(self, index):
        return self.first.getAfterAt(index)

    def get(self, index):
        return self.getNode(index).value

    def addFront(self, x):
        return self.first.insertAfter(x)

    def addBack(self, x):
        return self.first.insertBefore(x)

    def removeFront(self):
        return self.first.next.remove()

    def removeBack(self):
        return self.first.prev.remove()

l = DoublyLinkedList()
l.addBack(10)
l.addBack(20)
l.addBack(30)
assert l.size() == 3
assert l.get(2) == 30
assert l.removeFront() == 10
assert l.removeBack() == 30
```

**Oefening.** Implementeer de datastructuur in C++.