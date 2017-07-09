## Interface

## Class
### Display(Component)
public abstract int getColumns() : 문장 길이를 반환할 Method 선언

public abstract int getRows(): 문장 줄 수를 반환할 Method 선언

public abstract String getRowText(int row) : row에 해당하는 줄의 String을 반환할 Method 선언
	
public final void show() : 위 Method를 이용하여 Decorate한 문장을 출력(Template Method)

### Border extends Display(Decorator)
protected Display display : Decorate할 대상 Display. 자식 class에서 구현한 Method에서 Delegate 됨

### StringDisplay extends Display(ConcreteComponent)

### FullBorder extends Border(ConcreteDecorator)

### SideBorder extends Border(ConcreteDecorator)
## Related Patterns
[Adapter](https://github.com/lastknight00/design_pattern/wiki/Adapter)

[Strategy](https://github.com/lastknight00/design_pattern/wiki/Strategy)