## Interface
### Visitor
public void visit(Group group) : Group Instance를 방문할 때의 처리에 대한 선언

public void visit(Device device) : Device Instance를 방문할 때의 처리에 대한 선언


## Class
### ListVisitor extends Visitor(ConcreteVisitor)
public void visit(Group group) : Group Instance를 방문할 때의 처리에 대한 정의(Group의 accept를 호출)

public void visit(Device device) : Device Instance를 방문할 때의 처리에 대한 정의(Device의 accept를 호출)

### Element(Abstract)
public abstract void accept(Visitor visitor) : Visitor의 visit Method 내부에서 호출, 실제 구현은 Element를 상속받은 ObjectStructure나 ConcreteElement에서 구현

### Entity extend Element
[Composite Pattern](https://github.com/lastknight00/design_pattern/wiki/Composite)을 위한 클래스

### Group extends Entity(ObjectStructure)
public void accept(Visitor visitor) : visitor의 visit 를 호출(argument로 this를 전달)

public Iterator<Entity> iterator() : visitor가 visit를 처리하면서 필요한 ObjectStructure의 Iterator 객체를 반환

### TV extends Entity(ConcreteElement)
public void accept(Visitor visitor) : visitor의 visit 를 호출(argument로 this를 전달)

## Related Patterns
[Iterator](https://github.com/lastknight00/design_pattern/wiki/Iterator)

[Composite](https://github.com/lastknight00/design_pattern/wiki/Composite)

[Interpreter](https://github.com/lastknight00/design_pattern/wiki/Interpreter)