## Interface
### Iterable<T>(Aggregate)
Iterator<T> iterator() : Iterator 객체 반환

### Iterator<T>
boolean hasNext() : 다음 객체 존재 여부

T next() : 다음 객체 반환

## Class
### MyList<T> implements Iterable(ConcreteAggregate)
### MyListIterator<T> implements Iterator(ConcreateIterator)