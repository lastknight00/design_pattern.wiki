## Interface
### Builder
public void makeTitle(String title) : 결과물을 얻기 위해 필요한 과정을 위한 Method 선언

public void makeString(String str) : 결과물을 얻기 위해 필요한 과정을 위한 Method 선언

public void makeItems(String[] items) : 결과물을 얻기 위해 필요한 과정을 위한 Method 선언

public void close() : 결과물을 얻기 위해 필요한 과정을 위한 Method 선언

public String getResult() : 결과물을 반환

## Class
### Director
private Builder builder : 사용할 Concrete Builder

public Director(Builder builder) : Constructor에서 Builder를 Setting

public void construct() : Builder Interface의 Method들을 이용하여 결과물 생성([Template Method Pattern](https://github.com/lastknight00/design_pattern/wiki/Template-Method))(이후에 builderInstance.getResult()로 결과 Instance를 반환)

### HTMLBuilder implements Builder(ConcreteBuilder)

### TextBuilder implements Builder(ConcreteBuilder)

## Related Patterns
[Template Method](https://github.com/lastknight00/design_pattern/wiki/Template-Method)

[Composite](https://github.com/lastknight00/design_pattern/wiki/Composite)

[Abstract Factory](https://github.com/lastknight00/design_pattern/wiki/Abstract-Factory)

[Facade](https://github.com/lastknight00/design_pattern/wiki/Facade)