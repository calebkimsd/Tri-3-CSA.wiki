## Linked Lists

Main Points in discussion: 
- Queue: Add to tail, remove from head
- Stack: Add to head, remove from head
- A Queue is a first in first out format
- A Stack is a last in first out format 

Example Queue format: 


```
   public void add(T data) {
        // add new object to end of Queue
        LinkedList<T> tail = new LinkedList<>(data, null);

        if (head == null)  // initial condition
            this.head = this.tail = tail;
        else {  // nodes in queue
            this.tail.setNextNode(tail); // current tail points to new tail
            this.tail = tail;  // update tail
```


## Challenges

- Need to create tester methods for the queue 

```
public class Queue<T> implements Iterable<T> {
    LinkedList<T> head, tail;
```

Have to use code given and work on queue and stack.

# What is LinkedList?

 an ordered collection that contains many objects of the same type. Data in a Linked List is stored in a sequence of containers.

```
// create Integer type linked list
LinkedList<Integer> linkedList = new LinkedList<>();

// create String type linked list
LinkedList<String> linkedList = new LinkedList<>();

```

# Generics

```
List list = new LinkedList();
list.add(new Integer(1)); 
Integer i = list.iterator().next();
```

- What generics does is that it makes it possible to create classes that work with different data types.
- When we write code, through generics we are able to reuse lots of the existing code.