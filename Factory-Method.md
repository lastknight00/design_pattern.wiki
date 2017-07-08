## Interface
### Factory(Creator)
create(...) : Product 생성을 위한 Method Template 정의(Abstract로 선언된 Method를 사용)

Etc Abstract Methods... : create method에서 사용될 메소드들을 선언(Abstract, Default method 선언(단 호출 시, Exception 발생하도록 구현))

### Device(Product)

## Class
### TVFactory extends Factory(ConcreteCreator)
Etc Methods... : Factory Class의 create method에서 사용되는 method들의 정의

### TV extends Device(ConcreteProduct)

## Related Pattern
[Template Method](https://github.com/lastknight00/design_pattern/wiki/Template-Method)

[Singleton](https://github.com/lastknight00/design_pattern/wiki/Singleton)

[Composite](https://github.com/lastknight00/design_pattern/wiki/Composite)

[Iterator](https://github.com/lastknight00/design_pattern/wiki/Iterator)