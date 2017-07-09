## Interface
### Command(Command)
public void execute() : 명령을 수행할 동작을 정의할 Method 선언

### Drawable
public void draw(int x, int y) : 화면에 원을 그릴 메서드를 선언(패턴과는 무관)

## Class
### MacroCommand implements Command(Command Instance들의 집합)(ConcreteCommand)
private Stack<Command> commands : Command의 Instance들을 저장(Undo를 위하여 Stack에 저장)

public void execute() : commands에 축적된 Command Instance들의 execute method를 호출

public void append(Command cmd) : Command Instance들을 추가

public void undo() : Command Stack의 top을 제거하여 undo 기능을 수행

public void clear() : Command Stack의 초기화

### DrawCommand implements Command(단일 Command Instance)(ConcreteCommand)
public void execute() : 화면에 원을 그림

### DrawCanvas implements Drawable(Receiver)
public void paint(Graphics g) : MacroCommand에 축적된 Command들의 execute method를 수행

### Main(Client, Invoker)

## Related Patterns
[Composite](https://github.com/lastknight00/design_pattern/wiki/Composite)

[Memento](https://github.com/lastknight00/design_pattern/wiki/Memento)

[Prototype](https://github.com/lastknight00/design_pattern/wiki/Prototype)