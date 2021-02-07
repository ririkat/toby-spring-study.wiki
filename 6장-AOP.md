AOP는 IoC/DI, 서비스 추상화와 더불어 스플잉의 3대 기반기술의 하나다.

AOP의 도입 이유와 AOP를 이용해 트랜잭션 경계설정 기능을 깔끔하게 바꿔보자.





<br/>



#### 트랜잭션 코드의 분리

지금까지 작성한 코드에 한가지 찜찜한 구석은 트랜잭션 경계설정을 위해 넣은 코드이다.



비즈니스 로직이 주인이어야 할 메소드 안에 트랜잭션 코드가 더 많은 자릴를 차지하고 있는 모습이 못마땅하다.



##### 메소드 분리

분리 전

```java
public void upgradeLevels() throws Exception {
    PlatformTransactionManager transactionManager
        = new DataSourceTransactionManager(dataSource);

    TransactionStatus status =
        transactionManager.getTransaction(new DefaultTransactionDefinition());
    try {
        List<User> users = userDao.getAll();
        for (User user : users) {
            if (canUpgradeLevel(user)) {
                upgradeUser(user);
            }
        }
        transactionManager.commit(status);
    } catch (Exception e) {
        transactionManager.rollback(status);
        throw e;
    }
}
```

메소드 추출

```java
// 트랜잭션
public void upgradeLevels() throws Exception {
    PlatformTransactionManager transactionManager
        = new DataSourceTransactionManager(dataSource);

    TransactionStatus status =
        transactionManager.getTransaction(new DefaultTransactionDefinition());
    try {
        upgradeLevelsInternal();
        transactionManager.commit(status);
    } catch (Exception e) {
        transactionManager.rollback(status);
        throw e;
    }
}
//비즈니스 코드 메소드 추출
private void upgradeLevelsInternal() {
    List<User> users = userDao.getAll();
    for (User user : users) {
        if (canUpgradeLevel(user)) {
            upgradeUser(user);
        }
    }
}
```



<br/>



#### DI를 이용한 트랜잭션 분리

지금의 코드는 구체적인 구현 클래스를 직접 참조하고 있다. 이는 트랜잭션 코드를 어떻게 든 해서 밖으로 빼버리면 트랜잭션 기능이 빠진 서비스를 사용하게 되는 단점이 있다.

##### 직접 사용하는 것이 문제가 된다면 간접적으로 사용하면 된다.

인터페이스를 통해 간접적으로 접근하는 DI의 개념을 사용해보자.



<br/>



현재 구조는 UserSerivce 클래스와 그 사용 클라이언트 간의 관계가 강한 결합도로 고정되어 있다. 이 사이를 비집고 다른 무엇인가를 추가하기는 힘들다.



그래서 다음과 같이

- UserService를 인터페이스로 만든다. 그리고 클라이언트 코드는 인터페이스에만 의존

하게 만들어준다.

이렇게 DI를 통해 적용하는 방법을 쓰는 이유는 구현 클래스를 바꿔가면서 사용하기 위해서다.



<br/>



![AOP-1](https://gunju-ko.github.io//assets/img/posts/toby-spring/aop/AOP-1.png)

- UserServiceTx : 단지 트랜잭션의 경계설정이라는 책임을 맡고 있을 뿐이다. 또 다른 비즈니스 로직을 담고 있는 UserService의 구현 클래스에 실제적인 로직 처리 작업은 위임하는 것



<br/>

##### UserService 인터페이스 도입

```java
public interface UserService {
    void add(User user);
    void upgradeLevels();
}
```



트랜잭션 코드를 제거한 USerService 구현 클래스

```java
public class UserServiceImpl implements UserService {
    UserDao userDao;
    MailSender mailSender;
    
    public void upgradeLevel() {
        List<User> users = userDao.getAll();
        for (User user : users) {
            if (canUpgradeLevel(user)) {
                upgradeUser(user);
            }
        }
    }
}
```

이제 비즈니르 로직에만 충실한 깔끔한 코드가 되었다.



<br/>



#### 분리된 트랜잭션 기능

이제 비즈니스 트랜잭션 처리를 담은 UserServiceTx를 만들어보자.

- 기본적으로 UserService를 구현하게 만들다.
- 그리고 같은 인터페이스를 구현한 다른 오브젝트에게 작업을 위임하게 만들면 된다.
- 트랜잭션 경계설정 작업을 부여한다.



##### 트랜잭션이 적용된 UserServiceTx

```java
public class UserServiceTx implements UserService{
    private UserService userService;
    private PlatformTransactionManager transactionManager;

    public void setUserService(UserService userService) {
        this.userService = userService;
    }

    public void setTransactionManager(PlatformTransactionManager transactionManager) {
        this.transactionManager = transactionManager;
    }

    public void add(User user) {
        userService.add(user);
    }

    public void upgradeLevels() {
        TransactionStatus status = this.transactionManager
            .getTransaction(new DefaultTransactionDefinition());
        try {
            userService.upgradeLevels();
            this.transactionManager.commit(status);
        } catch (RuntimeException e) {
            this.transactionManager.rollback(status);
            throw e;
        }
    }
}
```

[작성중]

<br/>



#### 트랜잭션 적용을 위한 DI 설정

이제 남은 것은 설정 파일을 수정하는 부분이다.

- 먼저 트랜잭션 담당 오브젝트 사용 -> 트랜잭션 작업 진행
- 실제 사용자 관리 로직 담당 오브젝트 호출 -> 비즈니스 로직 수행



<br/>



스프링의 DI 설정에 의해 결국 만들어질 빈 오브젝트와 그 의존관계는 아래와 같이 구성돼야한다.

![AOP-1.1](https://gunju-ko.github.io//assets/img/posts/toby-spring/aop/AOP-1.1.png)



<br/>



#### 트랜잭션 결계설정 코드 분리의 장점

- 비즈니스 로직을 담당하고 있는 코드를 작성할 때는 트랜잭션과 같은 기술적인 내용에는 전혀 신경 쓰지 않아도 된다. 
- 비즈니스 로직에 대한 테스트를 손쉽게 만들어낼 수 있다.



<br/>



### 6.2 고립된 단위 테스트

가장 편하고 좋은 테스트 방법은 가능한 한 작은 단위로 쪼개서 테스트하는 것이다.

처음부터 작은 단위로 테스트하면서 진행하면, 나중에 덩치가 커져도 어렵지 않게 오류를 찾아낼 수 있다. 작은 단위의 테스트로 검증한 부분은 제외하고 접근할 수 있기 때문이다.



#### 복잡한 의존관계 속의 테스트

UserService의 구현 클래스들이 동작하려면 세 가지 타입의 의존 오브젝트가 필요하다.



UserServiceTest가 테스트하고자 하는 대상인 UserService는 사용자 정보를 관리하는 비즈니스 로직의 구현 코드다.

따라서, 테스트 단위는 UserService 클래스여야 한다.

하지만 UserService는 세 가지 의존관계를 갖고 있다. 따라서 의존관계의 오브젝트들도 테스트가 진행되는 동안 같이 실행되는 문제가 생긴다. 

이런 경우의 테스트는 준비하기 힘들다.



<br/>



#### 테스트 대상 오브젝트 고립시키기

그래서 테스트 대상을 고립시킬 필요가 있다.

방법은 테스트 대역을 사용하는 것이다.



#### 테스트를 위한 UserServicelmpl 고립

UserServicelmpl에 대한 테스트가 진행될 때 사전에 테스트를 위해 준비된 동작만 하도록 만든 두 개의 목 오브젝트에만 의존하는 완벽하게 고립된 테스트 대상으로 만들 수 있다.

의존 오브젝트나 외부 서비스에 의존하지 않는 고립된 테스트 방식으로 만든 UserServicelmpl은 아무리 그 기능이 수행돼도 그 결과가 DB 등을 통해서 남지 않으니, 기존의 방법으로는 작업 결과를 검증하기 힘들다. upgradeLevels()처럼 결과가 리턴되지 않는 경우는 더더욱 그렇다.

이럴 땐 테스트 대상인 UserServicelmpl과 그 협력 오브젝트인 UserDao에게 어떤 요청을 했는지를 확인하는 작업이 필요하다. 



#### UserDao 목 오브젝트

- getAll()에 대해서는 스텁으로서 update()에 대해서는 목오브젝트로서 동작하는 UserDao 타입의 테스트 대역이 필요하다.

```java
public class MockUserDao implements UserDao {

    private List<User> users;
    private List<User> updated = new ArrayList<>();

    public MockUserDao(List<User> users) {
        this.users = users;
    }

    @Override
    public List<User> getAll() {
        return this.users;
    }

    @Override
    public void update(User user) {
        this.updated.add(user);
    }

    public List<User> getUpdated() {
        return updated;
    }

    @Override
    public void deleteAll() {
        throw new UnsupportedOperationException();
    }

    @Override
    public int getCount() {
        throw new UnsupportedOperationException();
    }

    @Override
    public void add(User user) {
        throw new UnsupportedOperationException();
    }

    @Override
    public User get(String id) {
        throw new UnsupportedOperationException();
    }
}
```

- 사용하지 않을 메소드도 구현해줘야 한다면 UnsupportedOperationException을 던지도록 만드는 편이 좋다.
- MockUserDao에는 두 개의 User 타입 리스트를 정의해둔다.
  - getAll() 메소드가 호출되면 DB에서 가져온 것처럼 돌려주는 용도다.
  - 다른 하나는 update( ) 메소드를 실행하면서 넘겨준 업그레이드 대상 User 오브젝트를 저장해뒀다가 검증을 위해 돌려주기 위한 것이다.



<br/>



#### 테스트 수행 성능의 향상

- 고립된 테스트를 하면 테스트가 다른 의존 대상에 영향을 받을 경우를 대비해 복잡하게 준비할 필요가 없을 뿐만 아니라, 테스트 수행 성능도 크게 향상된다. 테스트가 빨리 돌아가면 부담 없이 자주 테스트를 돌려볼 수 있다.



#### 단위 테스트와 통합 테스트



##### 단위 테스트

> 테스트 대상 클래스를 목 오브젝트 등의 테스트 대역을 이용해 의존 오브젝트나 외부의 리소스를 사용하지 않도록 고립시켜서 테스트하는 것

##### 통합테스트

> 두 개 이상의, 성격이나 계층이 다른 오브젝트가 연동하도록 만들어 테스트하거나, 외부 리소스가 참여하는 테스트



이 두가지 테스트는 모두 개발자 테스트이다.



<br/>



##### 단위 테스트와 통합테스트 중 결정에 대한 가이드라인

- 항상 단위 테스트를 먼저 고려한다
- 외부 리소스를 사용해야만 가능한 테스트는 통합 테스트로 만든다.
- 여러 개의 단위가 의존관계를 가지고 동작할 때를 위한 통합 테스트는 필요하다. 다만 단위 테스트를 충분히 거쳤다면 통합 테스트의 부담은 상대적으로 줄어든다.
- 단위 테스트를 만들기가 너무 복잡하다고 판단되는 코드는 처음부터 통합 테스트를 고려해 본다.
- 스프링 테스트 컨텍스트 프레임워크를 이용하는 테스트는 통합 테스트다. 가능하면 스프링의 지원 없이 직접 코드 레벨의 DI를 사용하면서 단위 테스트를 하는 게 좋겠지만 스프링의 설정 자체도 테스트 대상이고, 스프링을 이용해 좀 더 추상적인 레벨에서 테스트해야 할 경우도 종종 있다. 이럴 땐 스프링 테스트 컨텍스트 프레임워크를 이용해 통합 테스트를 작성한다.
- 스프링이 지지하고 권장하는 깔끔하고 유연한 코드를 만들다보면 테스트도 그만큼 만들기 쉬워지고, 테스트는 다시 코드의 품질을 높여주고, 리팩토링과 개선에 대한 용기를 주기도 할 것이다. 반대로 좋은 코드를 만들려는 노력을 게을리하면 테스트 작성이 불편해지고, 테스트를 잘 만들지 않게 될 가능성이 높아진다.



<br/>



테스트는 코드가 작성되고 빠르게 진행되는 편이 좋다.

스프링이 지지하고 권장하는 유연한 코드를 만들다보면 테스트도 그만큼 만들기 쉬워지고 테스트는 다시 코드의 품질을 높여주고 리팩토링과 개선에 대한 용기를 주기도 할 것이다.


<br/>

### mockito

mockito란, Mock을 이용한 단위 테스트를 위한 Java mocking framework로 JUnit 위에서 동작합니다.


### 📝 mockito 사용법

mockito를 사용하기 위해서는 우선  `JUnti` 과 `mockito` 의 maven을 추가해줘야 합니다.


- mockito 추가
```xml
<dependency>
    <groupId>org.mockito</groupId>
    <artifactId>mockito-all</artifactId>
    <version>1.10.19</version>
</dependency>
```

- JUnit 추가
```xml
<dependency>
    <groupId>junit</groupId>
    <artifactId>junit</artifactId>
    <version>4.12</version>
</dependency>
```

****

자세한 사용법은 아래 `mockito` 의 메소드들의 예제를 통해 설명하도록 하겠습니다.
- mock() (@Mock, @InjectMocks)
- when()
- doThrow()
- doNothing()
- verify()
- spy() (@Spy)

#### mock()

> 목 객체를 만들어서 반환해주는 메소드
>  mock(클래스) 형식으로 사용


```java
@Test
public void example(){
    User user = mock(User.class);
    assertTrue( user != null );
}
```

<br/>

위의 예제처럼 클래스명을 넘겨서 사용하면 그에 맞는 mock 객체를 반환해주는 역할을 합니다.
mock()을 이용하여 직접 목 오브젝트를 구현해주지 않아도 손쉽게 클래스나 인터페이스의 mock을 만들 수 있는 메소드입니다.

<br/>

mock() 메소드 외에도 `@Mock` 이라는 어노테이션을 사용해서 목 객체를 만드는 방법도 있습니다.
또한, 단순 클래스가 아니라 클래스 내부에 다른 클래스를 포함한 경우에는 `@InjectMock` 이라는 어노테이션을 통해 @Mock이나 @Spy가 분은 목 객체를 @InjectMock 어노테이션이 붙은 객체의 멤버 클래스와 일치하면 주입시켜 사용할 수 있도록 해주는 역할을 합니다.

#### when()
> 특정 목 객체를 만들었다면 이 객체로부터 특정 조건을 지정할 수 있습니다. 이 때 사용하는 것이`when()` 메소드입니다. 
> when(지정메소드).thenReutn(반환값); 형식으로 특정 메소드에 대한 반환값을 설정하는 형식으로 사용할 수 있습니다.

<br/>

- 예시

```java
@Test
public void example(){
    User user = mock(User .class);
    when(user .getName()).thenReturn("Brryu");
    when(user .getAge()).thenReturn(28);
    doNothing().when(p).setAge(anyInt());
    assertTrue("Brryu".equals(user .getName()));
    assertTrue(28== user .getAge());
}
```
이런 식으로 사용할 수 있습니다.
`donothing()`은 void로 선언된 메소드에 when()을 걸고 싶을 때 앞에 붙여주면 됩니다.


#### verify()
> 해당 구문이 호출 되었는지를 체크합니다.

```java
@Test
public void example(){
    User u = mock(User .class);
    doNothing().when(u).setAge(anyInt());
    u.setAge(20);
    // 호출했는지 체크
    verify(u).setAge(anyInt()); //success
    // 최소 한번 이상 호출했는지 체크
    verify(u, atLeastOnce()).setAge(anyInt()); //success
    // n번 이상 호출 했는지 체크  n = 횟수
    verify(u, atMost(n)).setAge(anyInt()); //success
    // 지정된 시간(millis) 안으로 메소드를 호출 했는지 체크
    verify(u, timeout(100)).setName(any(String.class)); // fail
    // never()를 추가하면 호출 안했는지를 체크함
    verify(u, never()).setAge(anyInt()); //fail
}
```


<br/>

when()이나 verify()를 통해 특정 메소드나 조건에 대한 체크를 했다면, 예외도 던질 수 있어야 겠죠. 이런 예외는 `doThrow()` 를 통해 사용할 수 있습니다.

<br/>

#### doThrow()
> 예외를 던져주는 메소드 주로 when()과 함께 쓰인다.

```java
@Test(expected = IllegalArgumentException.class)
public void example(){
    User user= mock(User.class);
    doThrow(new IllegalArgumentException()).when(user).setName(eq("Brryu"));
    String name = "Brryu";
    user.setName(name); //
}
```

<br/>

#### spy()
> 가상의 mock 인스턴스를 만들어서 사용하는 mock()과는 달리 실제 인스턴스를 사용해서 mocking하는 메소드, mockito의 메소드로 행위를 지정해주지 않으면 , 객체를 만들 때 사용한 실제 인스턴스의 메소드를 호출함.
> 반드시 실제 인스턴스가 필요하기 때문에 초기화나, 인덱스가 없는 경우 에러가 발생할 수 있지만 doReturn을 사용해서 문제를 회피할 수 있습니다.

<br/>

```java

List list = new LinkedList();
List spy = spy(list);

when(spy.size()).thenReturn(100); // stubbing

spy.add("one");
spy.add("two");

System.out.println(spy.get(0)); // one
System.out.println(spy.size()); // 100

verify(spy).add("one");
verify(spy).add("two");

// Wrong use case
when(spy.get(10)).thenReturn("foo"); // IndexOutOfBoundsException

// use doReturn() instead
doReturn("foo").when(spy).get(0);
```

****

<br/>
이해가 되지 않는 부분은 코멘트 부탁드립니다.

감사합니다.

<br/>


## 6.3 다이내믹 프록시와 팩토리 빈



### 6.3.1 프록시와 프록시 패턴, 데코레이션 패턴

단순히 확장성을 고려해서 한가지 기능을 분리한다면 전략 패턴을 사용하면 된다.

하지만 전략패턴으로는 부가기능 구현 코드만을 분리했을 뿐, 위임을 통해 기능을 사용하는 코드는 여전히 핵심 코드와 함께 남아 있다.

부가기능을 완전히 분리하게 되면, 부가기능이 핵심기능을 사용하는 구조가 되어야 한다.

부가기능이 마치 자신이 핵심 기능을 가진 클래스인 것처럼 꾸며서, 클라이언트가 자신을 거쳐서 핵심기능을 사용하도록 만들어야 한다.

- 클라이언트는 인터페이스를 통해서 기능을 사용
- 부가기능도 같은 인터페이스를구현하여 클라이언트가 사용하는 기능으로 끼어들어야 함



<br/>



#### 프록시 ( proxy )

자신이 클라이언트가 사용하려고 하는 실제 대상인 것처럼 **위장** 해서 클라이언트의 요청을 받아주는 것

- ##### 타깃 ( target )  or 실체 ( real subject ) 

  > 프록시를 통해 최종적으로 요청을 위임받아 처리하는 실제 오브젝트

- ##### 프록시의 특징

  - 타깃과 같은 인터페이스를 구현
  - 타깃을 제어할 수 있는 위치에 있음

- ##### 사용목적

  - 클라이언트가 타깃에 **접근**하는 방법을 **제어**하기 위해
  - 타깃에 **부가적인 기능**을 **부여**해주기 위해



<br/>



#### 데코레이터 패턴

타깃에 **부가적인 기능**을 런타임 시 **다이나믹**하게 **부여**해주기 위해 **프록시**를 사용하는 **패턴**

> 다이나믹하게 기능을 부가 == 프록시와 타깃의 연결 순서와 방법이 정햐져 있지 않음

- 실제 내용물은 동일하지만 부가적인 효과를 부여해줄 수 있음.
- 타깃코드와 호출 방법을 변경하지 않고 새로운 기능을 추가할 때 유용한 방법
- 여러 개의 프록시 사용 가능 (단계적으로 위임하는 구조로 만들어 사용)
- 대표 예 : java.io.InputStream, java.io.OutputStream 구현 클래스



<br/>



`스프링의 DI` 를 사용하여 인터페이스를 통한 데코레이터 정의와 런타임 시의 다이나믹한 구성 방법을 설정하면 편리하다.

- 데코레이터 빈의 프로퍼티로 같은 인터페이스를 구현한 다른 데코레이터 또는 타깃 빈을 설정



<br/>



#### 프록시 패턴

> - 일반적인 사용의 프록시
>
>   클라이언트와 사용 대상 사이에 대리 역할을 맡은 오브젝트를 두는 방법의 총칭
>
> - 디자인 패턴의프록시 패턴
>
>   프록시를 사용하는 방법 중에서 타깃에 대한 접근 방법을 제어하려는 목적을 가진 경우



<br/>



##### :bulb: 프록시 패턴의 프록시

- 타깃의 기능을 확장하거나 추가하지 않는다.
- 클라이언트가 타깃에 접근하는 방식을 변경해준다.



#### 프록시 패턴의 적용

##### :bulb: 타깃 오브젝트에 대한 레퍼런스가 미리 필요한 경우

기본적으로 꼭 필요한 시점까지 타깃 오브젝트를 생성하지 않는 편이 좋다.

그런데 타깃 오브젝트에 대한 **레퍼런스가 미리 필요**한 경우가 있을 수 있다.

프록시 패턴은 이 경우에 적용하면 된다.

- 타깃 오브젝트에 대한 레퍼런스를 넘겨야 할 떄, 실제 타깃 오브젝트를 만드는 대신 프록시를 넘겨주는 것
- 이는 프록시를 통해 불필요한 경우의 생성을 최소화 해준다.



<br/>



##### :bulb: 원격 오브젝트를 이용하는 경우

원격 오브젝트를 이용하는 경우에도 프록시를 사용하면 편리하다.

다른 서버에 존재하는 오브젝트를 사용해야 한다면,

원격 오브젝트에 대한 프록시를 만들어두고, 클라이언트는 마치 로컬에 존재하는 오브젝트를 쓰는 것처럼 프록시를 사용하게 할 수 있다.



<br/>



##### :bulb: 타깃에 대한 접근권한을 제어할 경우

- 프록시의 특정 메소드를 사용하려고 하면 접근이 불가능하다고 예외 발생 시킴
- 데코레이터와 달리 프록시 패턴은 자신이 접근할 타깃 정보를 알고 있는 경우가 많다.
- 인터페이스를 위윔하도록 만들 수도 있음.



<br/>



##### :bulb: 프록시 패턴과 데코레이터 패턴의 혼용

두 패턴 모두 인터페이스를 위임하도록 만들 수 있기 때문에 혼용하여 사용될 수도 있다.

예를 들어 접근제한 프록시 패턴과 페이징 기능을 추가하는 프록시를 둔 데코레이터 패턴을 함께 적용할 수도 있다.



<br/>



##### 앞으로의 `프록시`

- 타깃과 동일한 인터페이스 구현
- 클라이언트와 타깃사이에 존재
- 기능의 부가 또는 접근 제어를 담당하는 오브젝트



<br/>



### 6.3.2 다이나믹 프록시



#### :sweat: 개발자들이 프록시를 만들지 않으려고 하는 이유

프록시 생성의 번거로움

- 매번 새로운 클래스 정의
- 인터페이스 구현 메소드를 일일이 구현해서 위임하는 코드를 넣어야 함



<br/>

그렇다면 프록시도 목 프레임워크처럼 일일이 모든 인터페이스를 구현해서 클래스를 새로 정의하지 않고도 편리하게 만들어서 사용할 방법은 없을까?



<br/>



#### :sweat: 프록시의 구성과 프록시 작성의 문제점

- 타깃과 같은 메소드를 구현하고 있다가 메소드가 호출되면 타깃 오브젝트로 **위임**한다.

  ##### :pencil2: 위임하는 코드를 작성하기 번거로움

- 지정된 요청에 대해서는 **부가기능**을 수행한다.

  ##### :pencil2: 부가기능 코드가 중복될 가능성이 많음



<br/>



부가기능 중복 문제의 경우는 코드 분리를 통해 어떻게든 해결리 가능하지만

위임 기능 문제는 간단하지 않다.



<br/>



#### :bulb: 해결책

**JDK의 다이나믹 프록시**

다이나믹 프록시는 리플렉션 기능을 이용해 프록시를 만들어준다.



<br/>



#### 리플렉션

자바의 코드 자체를 추상화해서 접근하도록 만든 것

- Object.getClass() : 클래스 정보 리턴
- Class.getMethod(메소드명) : 해당 클래스의 특정 메소드 정보 리턴
- Method.invoke(파라미터) : 파라미터에 대한 메소드 실행 결과값 리턴



<br/>



#### 다이나믹 프록시 동작방식 (예시코드 기준)

![다이나믹 프록시의 동작방식](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=http%3A%2F%2Fcfile6.uf.tistory.com%2Fimage%2F99B197505C4266501FACA3)

- 다이나믹 프록시 : 프록시 팩토리에 의해 런타임 시 다이내믹하게 만들어지는 오브젝트

- 클라이언트는 다이나믹 프록시를 통해 타깃의 인터페이스를 사용할 수 있다.

- 부가기능은 따로 InvocationHandler를 구현한 오브젝트에 담으며 다음과 같이 하나의 메소드를 갖고 있다.

```java
public Object invoke(Object proxy, Method method, Object[] args)
```

- invoke()는 리플렉션의 Method 인터페이스, 메소드 호출에 필요한 파라미터값(args)를 파라미터로 받는다.

- 인터페이스의 메소드가 아무리 많아도 invoke() 메소드 하나로 모두 처리 가능



<br/>



다이나믹 프록시 적용 부분은 코드 참조



<br/>



### 6.3.4 다이나믹 프록시를 위한 팩토리 빈

다이나믹 프록시 오브젝트는 일반적인 스프링의 빈으로는 등록할 방법이 없다.

스프링의 빈은 기본적으로 클래스의 이름과 프로퍼티로 정의되는데, 클래스 이름을 가지고 있지 않는 경우에는 정의할 방법이 없기 때문이다.

(내부적으로 다이나믹하게 정의하기 때문에 다이나믹 프록시 오브젝트의 클래스가 어떤 것인지도 알 수 없기 때문)



<br/>



#### 팩토리 빈

스프링을 대신해서 오브젝트의 생성로직을 담당하도록 만들어진 특별한 빈

- FactoryBean 인터페이스 구현을 통해 팩토리 빈을 생성할 수 있음
  - getObject() : 빈 오브젝트를 생성해서 돌려주는 메소드
  - getObjectType() : 생성되는 오브젝트의 타입을 알려주는 메소드
  - isSingleton() : getObject()가 돌려주는 오브젝트가 항상 같은 싱글톤 오브젝트인지 알려주는 메소드



#### 팩토리 빈의 설정 방법

팩토리 빈의 설정은 일반 빈과 다르지 않다.

##### :pencil2: 다른점

- message 빈 오브젝트의 타입 = Message 타입 ( MessageFactoryBean이 아님 ) 
- message 빈의 오브젝트 = getObject() 메소드가 생성해주는 오브젝트



#### 다이나믹 프록시를 만들어주는 팩토리 빈

팩토리 빈을 사용하면 다이나믹 프록시 오브젝트를 스프링의 빈으로 만들어줄 수 있다.

팩토리 빈의 getObject() 메소드에 다이나믹 프록시 오브젝트를 만들어주는 코드를 넣으면 된다.



### 6.3.5 프록시 팩토리 빈 방식의 장점과 한계



#### 프록시 팩토리 빈 방식의 장점

- 데코레이터 패턴의 두 가지 문제점 ( 코드 중복 문제, 인터페이스 구현 문제 )를 해결해준다.
- 다이나믹 프록시 생성 코드도 제거 가능



#### 프록시 팩토리 빈의 한계

- 한 번에 여러 개의 클래스에 공통적인 부가기능을 제공하는 것은 지금까지 살펴본 방법으로는 불가능
- 비슷한 프록시 팩토리 빈의 설정이 중복되는 것을 막을 수 없음.
- 하나의 타깃에 여러 개의 부가기능을 적용하면 설정파일이 급격히 복잡해짐
- TransactionHandler 오브젝트가 프록시 팩토리 빈 개수만큼 만들어짐.



## 6.4 스프링의 프록시 팩토리 빈

이러한 문제에 스프링은 어떤 해결책을 제시하는지 살펴볼 차례다



### 6.4.1 ProxyFactoryBean

프록시를 생성해서 빈 오브젝트로 등록하게 해주는 팩토리 빈

- 순수하게 프록시 생성하는 작업만 담당
- 부가기능은 별도의 빈에 둘 수 있음



ProxyFactoryBean 부가기능 인터페이스

#### MethodInterceptor

- 타깃 오브젝트에 대한 정보까지 함께 제공받음
- 타깃이 다른 여러 프록시에서 함께 사용 가능

- 싱글톤 빈으로 등록 가능



#### 어드바이스

> 타깃이 필요없는 순수한 부가기능을 담은 오브젝트
>
> MethodInvocation처럼 타깃 오브젝트에 적용하는 부가기능을 담은 오브젝트

- 타깃 메소드를 직접 호출하는 것은 프록시가 메소드 호출에 따라 만드는 Invocation 콜백의 역할이다.

- 재사용 가능한 기능을 만들어 두고 바뀌는 부분(콜백 오브젝트, 메소드 호출정보)만 외부에서 주입하는 전형적인 템플릿/콜백 구조이다.

- 어드바이스가 일종의 템플릿이 되고 MethodInvocation 오브젝트가 콜백이 되는 것이다.

- 독립적인 싱글톤 빈으로 등록하고 DI를 주입해서 여러 프록시가 사용할 수 있다.



#### 포인트컷

> 부가기능 적용 대상 메소드 선정 방법
>
> 어드바이스를 적용할 조인 포인트를 선별하는 작업
>
> 클래스를 선정하고 그 안의 메소드를 선정하는 기능을 가짐



#### 어드바이저

포인트컷 + 어드바이스







#### 











