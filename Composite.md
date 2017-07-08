## Interface

## Class
### Entity(Component)
List<Entity> getList() : Entity를 상속받은 객체를 반환(Leaf일 경우 Null 혹은 Exception 반환)

abstract int getDeviceNum() : Entity에 속한 Leaf 수를 반환

abstract void print(int level) : 정보 출력

Entity add(final Entity group) : Entity에 Entity를 상속받은 객체를 추가(Leaf일 경우 아무 일도 하지 않음)

### Group extends Entity(Composites)
@Override List<Entity> getList() : Entity를 상속받은 객체를 반환

int getDeviceNum() : 재귀를 통하여 Leaf의 총 갯수 반환

void print(int level) : 재귀를 통하여 모든 Entity 정보 출력

Entity add(final Entity group) : Entity에 Entity를 상속받은 객체를 추가

### Device extends Entity(Leaf)
int getDeviceNum() : 1을 반환

void print(int level) : Device 정보 출력
## Related Patterns
[Command](https://github.com/lastknight00/design_pattern/wiki/Command)

[Visitor](https://github.com/lastknight00/design_pattern/wiki/Visitor)

[Decorator](https://github.com/lastknight00/design_pattern/wiki/Decorator)