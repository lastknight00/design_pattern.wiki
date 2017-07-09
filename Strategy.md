## Interface
### SortingStrategy(Strategy)
public List<T> sort() : Strategy를 이용하기 위한 Method 선언

## Class
### BubbleSort implements SortingStrategy(ConcreteStrategy)
public List<T> sort() : Bubble Sort를 이용한 실제 정렬을 구현

### PigeonholeSort implements SortingStrategy(ConcreteStrategy)
public List<T> sort() : Pigeonhole Sort를 이용한 실제 정렬을 구현

### SmartSort(Context)
public SmartSort(List<T> list) : list 내용을 분석하여 SortingStrategy를 상속한 실제 구현을 선택

public List<T> sort() : SortingStrategy의 실제 구현된 인스턴스에 sort 기능을 위임

## Related Patterns
[Flyweight](https://github.com/lastknight00/design_pattern/wiki/Flyweight)

[Abstract Factory](https://github.com/lastknight00/design_pattern/wiki/Abstract-Factory)

[State](https://github.com/lastknight00/design_pattern/wiki/State)