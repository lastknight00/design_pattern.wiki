## Interface
### PrintInterface(Target)
public void printWeak() : Client에 제공할 method 선언

public void printStrong() : Client에 제공할 method 선언

## Class
### PrintClass(Target, Delegate를 이용)
public void printWeak() : Client에 제공할 method 선언

public void printStrong() : Client에 제공할 method 선언

### PrintBanner implements PrintInterface(Adapter)

### PrintBannerDelegate extends PrintClass(Adapter)
private Banner banner : 다중 상속 불가로 Adaptee를 필드로 가짐
	
public PrintBannerDelegate(String string) : 생성자에서 Adaptee 필드 생성

### Banner(Adaptee)
public void showWithParen() : Adapter에서 사용할 대상 Method
	
public void showWithAster() : Adapter에서 사용할 대상 Method

## Related Patterns
[Bridge](https://github.com/lastknight00/design_pattern/wiki/Bridge)

[Decorator](https://github.com/lastknight00/design_pattern/wiki/Decorator)
