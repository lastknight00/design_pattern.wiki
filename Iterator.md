## Interface
### Iterable<T>(Aggregate)
Iterator<T> iterator() : Iterator 객체 반환

### Iterator<T>
boolean hasNext() : 다음 객체 존재 여부

T next() : 다음 객체 반환

## Class
### MyList<T> implements Iterable(ConcreteAggregate)
### MyListIterator<T> implements Iterator(ConcreateIterator)

## Related Pattern
[Visitor](https://github.com/lastknight00/design_pattern/wiki/Visitor)

[Composite](https://github.com/lastknight00/design_pattern/wiki/Composite)

[Factory Method](https://github.com/lastknight00/design_pattern/wiki/Factory-Method)