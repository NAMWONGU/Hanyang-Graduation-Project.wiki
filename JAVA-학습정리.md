## 1. Reflection <br></br>
구체적인 클래스 타입을 알지 못해도, 메모리에 로드된 클래스들에 관한메소드, 타입, 변수들을과 같은 정보들에 접근할 수 있게 해준다.
```
<자바 primitive type에 대한 클래스 정보를 얻는 방법>
방법 1 : Class c = Class.forName("java.lang.String");
방법 2 : Class c = int.class;
방법 3 : 기본형의 경우 (Integer 와 같은) Wrapper 에 기정의된 TYPE을 사용한다. Class c = Integer.TYPE;
```
```
<Reflection 을 사용한 Set up>
첫번째 step : 수정하기를 원하는 클래스의 java.lang.Class 객체를 얻어야한다.
두번째 step : getDeclaredMethods와 같은 메소드를 Call 해서, 클래스에 정의된 모든 메소드의 리스트를 얻는다.
세번째 step : 정보수정을 위한 Reflection API를 사용한다.
```
```
<이름으로 메소드 실행 예시>
public class method2 {
	public int add(int a, int b) {
		return a + b;
	}

	public static void main(String args[]) {
		try {
			Class cls = Class.forName("method2");
			Class partypes[] = new Class[2];
			partypes[0] = Integer.TYPE;
			partypes[1] = Integer.TYPE;
			Method meth = cls.getMethod("add", partypes);
			method2 methobj = new method2();
	//여기서 만약 객체 생성을 안했다면 실행하진 못했을 것!
			Object arglist[] = new Object[2];
			arglist[0] = new Integer(37);
			arglist[1] = new Integer(47);
			Object retobj = meth.invoke(methobj, arglist);
			Integer retval = (Integer) retobj;
			System.out.println(retval.intValue());
		} catch (Throwable e) {
			System.err.println(e);
		}
	}
}
```

## 2. Annotation <br></br>
어노테이션은 본질적인 목적은 소스 코드에 메타데이터를 표현하는 것. 단순히 부가적인 표현뿐만 아니라 리플렉션reflection을 이용하면 어노테이션 지정만으로도 원하는 클래스를 주입한다는지 하는 것이 가능.

```
자바에서는 기본적으로 제공하는 어노테이션들이 존재합니다.
@Override - 메소드가 오버라이드 됐는지 검증합니다. 만약 부모 클래스 또는 구현해야할 인터페이스에서 해당 메소드를 찾을 수 없다면 컴파일 오류가 납니다.
@Deprecated - 메소드를 사용하지 말도록 유도합니다. 만약 사용한다면 컴파일 경고를 일으킵니다.
@SuppressWarnings - 컴파일 경고를 무시하도록 합니다.
@SafeVarargs - 제너릭 같은 가변인자 매개변수를 사용할 때 경고를 무시합니다. (자바7 이상)
@FunctionalInterface - 람다 함수등을 위한 인터페이스를 지정합니다. 메소드가 없거나 두개 이상 되면 컴파일 오류가 납니다. (자바 8이상)
```
```
위에서 본 기본 어노테이션 외에도 메타 어노테이션Meta Annotation들이 있습니다. 이 메타 어노테이션을 이용해 커스텀 어노테이션을 만들어낼 수 있습니다.
@Retention - 어노테이션의 범위(?)라고 할 수 있겠습니다. 어떤 시점까지 어노테이션이 영향을 미치는지 결정합니다.
@Documented - 문서에도 어노테이션의 정보가 표현됩니다.
@Target - 어노테이션이 적용할 위치를 결정합니다.
@Inherited - 이 어노테이션을 선언하면 부모클래스에서 어노테이션을 상속 받을 수 있습니다.
@Repeatable - 반복적으로 어노테이션을 선언할 수 있게 합니다.
```
```
<Declare Custom Annotation>
@Inherited
@Documented
@Retention(RetentionPolicy.RUNTIME) // 컴파일 이후에도 JVM에 의해서 참조가 가능합니다.
//@Retention(RetentionPolicy.CLASS) // 컴파일러가 클래스를 참조할 때까지 유효합니다.
//@Retention(RetentionPolicy.SOURCE) // 어노테이션 정보는 컴파일 이후 없어집니다.
@Target({
        ElementType.PACKAGE, // 패키지 선언시
        ElementType.TYPE, // 타입 선언시
        ElementType.CONSTRUCTOR, // 생성자 선언시
        ElementType.FIELD, // 멤버 변수 선언시
        ElementType.METHOD, // 메소드 선언시
        ElementType.ANNOTATION_TYPE, // 어노테이션 타입 선언시
        ElementType.LOCAL_VARIABLE, // 지역 변수 선언시
        ElementType.PARAMETER, // 매개 변수 선언시
        ElementType.TYPE_PARAMETER, // 매개 변수 타입 선언시
        ElementType.TYPE_USE // 타입 사용시
})
public @interface MyAnnotation {
    /* enum 타입을 선언할 수 있습니다. */
    public enum Quality {BAD, GOOD, VERYGOOD}
    /* String은 기본 자료형은 아니지만 사용 가능합니다. */
    String value();
    /* 배열 형태로도 사용할 수 있습니다. */
    int[] values();
    /* enum 형태를 사용하는 방법입니다. */
    Quality quality() default Quality.GOOD;
}
```
```
<Simple Example>

import java.lang.annotation.ElementType;
import java.lang.annotation.Retention;
import java.lang.annotation.RetentionPolicy;
import java.lang.annotation.Target;

/**
 * String 문자열을 주입하기 위해 선언하는 어노테이션입니다.
 * FIELD에만 선언가능하고 JVM이 어노테이션 정보를 참조합니다.
 */
@Target(ElementType.FIELD)
@Retention(RetentionPolicy.RUNTIME)
public @interface StringInjector {
    String value() default "This is StringInjector.";
}

//어노테이션을 적용할 클래스
public class MyObject {
    @StringInjector("My name is JDM.")
    private String name;

    @StringInjector
    private String defaultValue;

    @StringInjector
    private Integer invalidType;

    public String getName() {
        return name;
    }
    public String getDefaultValue() {
        return defaultValue;
    }
    public Integer getInvalidType() {
        return invalidType;
    }
}

//실제 어노테이션을 찾고 주입하는 역할을 하는 컨테이너 클래스입니다
public class MyContextContainer {

    public MyContextContainer(){}

    /**
     * 객체를 반환하기 전 어노테이션을 적용합니다.
     * @param instance
     * @param <T>
     * @return
     * @throws IllegalAccessException
     */
    private <T> T invokeAnnonations(T instance) throws IllegalAccessException {
        Field [] fields = instance.getClass().getDeclaredFields();
        for( Field field : fields ){
            StringInjector annotation = field.getAnnotation(StringInjector.class);
            if( annotation != null && field.getType() == String.class ){
                field.setAccessible(true);
                field.set(instance, annotation.value());
            }
        }
        return instance;
    }

    /**
     * 매개변수로 받은 클래스의 객체를 반환합니다.
     * @param clazz
     * @param <T>
     * @return
     * @throws IllegalAccessException
     * @throws InstantiationException
     */
    public <T> T get(Class clazz) throws IllegalAccessException, InstantiationException {
        T instance = (T) clazz.newInstance();
        instance = invokeAnnonations(instance);
        return instance;
    }
}

//위의 코드들을 전부 통합해 만든 테스트 코드
public class AnnotationDemo {
    public static void main(String[] args) throws IllegalAccessException, InstantiationException {
        // 컨텍스트 컨테이너를 초기화 합니다.
        MyContextContainer demo = new MyContextContainer();

        // MyOjbect 객체를 하나 받아옵니다.
        MyObject obj = demo.get(MyObject.class);

        System.out.println(obj.getName()); // print is "My name is JDM."
        System.out.println(obj.getDefaultValue()); // print is "This is StringInjector."
        System.out.println(obj.getInvalidType()); // print is "null".
    }
}


```
## 3. 람다식
Java8에 추가된 기능으로 식별자 없이 실행 가능한 함수 표현식이다.
> **식별자 (Identifiers)** <br></br> 식별자는 변수, 상수, 클래스, 인터페이스, 패키지 등과 같은 개체(entity)의 이름을 붙일 때 사용된다. 즉, 변수명, 상수명, 클래스명, 패키지명 등을 선언할 때 붙이는 이름이 식별자이다. 

기본적인 사용형태는 다음과 같다.
```
( parameters ) -> expression body
( parameters ) -> { expression body }
() -> { expression body }
() -> expression body
```
다음은 기본적인 예제이다.
```
<example>
// Thread - traditional
new Thread(new Runnable() {
	@Override
	public void run() {
		System.out.println("Hello World.");
	}
}).start();
```
```
// Thread - Lambda Expression
new Thread(()->{
	System.out.println("Hello World.");
}).start();
```
람다식을 위한 인터페이스에서 추상 메소드는 단 하나여야 한다. <br></br>
그리고 @FunctionalInterface을 추가하여 메소드를 한개만 생성하도록 제한해두면 다음과 같이 사용이 가능해진다.
```
@FunctionalInterface
interface Func {
	public int calc(int a, int b);
}
```
```
Func add = (int a, int b) -> a + b;
```

## 4. Enum vs Constants
### 1. Enum은 type safety, Constants는 value safety이다.
> **Type safety** <br></br> 어떠한 operation도 정의되지 않은 결과를 내놓지 않는것, 즉, 예측불가능한 결과를 내지 않는것을 뜻한다. 예를 들면, 1 + 1 = 2 이지만, 1 + "1" 의 연산에 대해서는 결과를 알 수 없다. 
Type-Safe하다고 알려진 언어에서는 이를 에러처리를 해주지만, Type-Safe하지 않은 언어, 예를 들어 자바스크립트같은 언어에서는 이것을 "11" 로 처리한다. 그래서 Javascript는 Type-Safe하다고 하지 않는다. 일반적으로, c# / java 와 같은 언어들을 일반적으로 type-safe 하다라고 한다.
```
public class CurrencyDenom {
   public static final int PENNY = 1;
   public static final int NICKLE = 5;
   public static final int DIME = 10;
   public static final int QUARTER = 25;
}
어느 유효한 int value값을 할당하려 해도 저 값을 대표하는 coin이 없다. 즉, 해당 PENNY라는 Type이 전혀 안정적이지가 않고 아무 값이나 할당이 가능하다. 그러나 Enum의 경우 다음과 같이 처리가 가능하다.
public enum Currency {PENNY, NICKLE, DIME, QUARTER};
Currency coin = Currency.PENNY;
coin = 1; //compilation error
```
### 2. singleton을 항상 보장한다.
```
enum은 내부적으로 구현이 될 때,
1. complie할 때, 명시적으로 enum의 instance가 있으면 안되도록 막아놓았다. 
2. final clone method를 통해 enum constants가 절대로 clone이 안되도록 막아놓았다.
3. 특별한 serialization mechanism을 통해서 deserialization의 결과로도 절대로 instance를 생성 할 수 없다.
4. Reflective instantiation or enum type이 금지되었다.
```
4가지 이유로 인해서 절대로 instance를 생성 할 수 없고, 오로지 하나의 instance밖에 없기에 == 연산자를 enum을 비교하는데 사용이 가능하고, identity하다.

> #### Reflective instantiation 
>Object instance = Class.forName("Foobar").newInstance(); 이런 것처럼 reflection을 통해서 instance를 생성하려고 하는 것.

> #### identity vs equality 
>```
>Integer a = new Integer(1);
>Integer b = a;
>```
>a is identical to b.
>```
>Integer c =  new Integer(1);
>Integer d = new Integer(1);
>```
>c is equal but not identical to d. <br></br>
>즉, identity는 두 object가 같은 메모리를 공유하고 있는지를 결정한다. <br></br>
>그러나 equality는 두 object가 같은 state인지만을 결정한다. <br></br>

### 3. define과 override method의 장점이 있다.
### 4. switch구문에서 enum의 value들을 별도의 처리 없이 사용할 수 있다.
### 5. Enum의 value들을 ordinal() 을 통해서 sequentialization 할 수 있다.
### 6. java compiler는 자동으로 enum의 value들을 리턴하는 static values() 메서드를 제공한다.

## 5. 익명클래스(Anonymous class)
### 1. 의미
익명클래스는 말 그대로 익명의 성질을 가진 클래스라는 뜻이다.
<br></br>
<br></br>
즉 이름이 없는 클래스라고 불리우는데, 클래스의 선언과 객체의 생성을 동시에 하기 때문에 단 한번만 사용될 수 있고 오직 하나의 객체만을 생성할 수 있는 일회용 클래스이다.
<br></br>
<br></br>
이름이 없기 때문에 생성자도 가질수 없으며, 조상클래스의 이름이나 구현하고자 하는 인터페이스의 이름을 사용해서 정의하기 때문에 하나의 클래스로 상속받는 동시에 인터페이스를 구현하거나 둘 이상의 인터페이스를 구현할 수 없다. 오로지 단 하나의 클래스를 상속받거나 단 하나의 인터페이스만을 구현할 수 있다.
### 2. 예시
```
<getter와 setter를 사용한 간단한 Test란 class>
public class Test{
    private int num = 1;
    public int getNum(){
        return this.num;
    }
    public void setNum(int num){
        this.num = num;
    }
}
```
이를 평상시처럼 인스턴스를 사용 할 경우
```
Test t1 = new Test();
```
이를 이름이 없는 클래스로 사용할 경우
```
Test t1 = new Test(){ 
    public int num = 10; 
    @Override 
        public int getNum(){ 
        return this.num; 
    } 
};
```
즉, t1 instance는 Test라는 class를 상속받은 어떤 이름이 없는 클래스의 instance인 것이다. 즉 그 클래스의 딱 한번만 만들어진 instance의 하나인 것이다. 
<br></br>
<br></br>
그리고 우리는 이러한 것을 안드로이드의 onclick listener를 전달할때라든지 이럴 때 많이 사용한다.
### 3. 사용하는 이유.
자바는 함수포인터를 제공하지 않는다. 
<br></br>
그래서 이를 객체참조를 통해 유사한 효과를 얻을 수 있다.
<br></br>
그리고 익명클래스를 사용하여 메서드자체를 넘기진 못하지만 그를 감싼 익명클래스를 넘기는 것이다.