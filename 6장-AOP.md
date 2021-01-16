AOP는 IoC/DI, 서비스 추상화와 더불어 스플잉의 3대 기반기술의 하나다.

AOP의 도입 이유와 AOP를 이용해 트랜잭션 경계설정 기능을 깔끔하게 바꿔보자.





<br/>



#### 트랜잭션 코드의 분리

지금까지 작성한 코드에 한자기 찜찜한 구석은 트랜잭션 경계설정을 위해 넣은 코드이다.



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

스프링이 ㅣ지하고 권장하는 유연한 코드를 만들다보면 테스트도 그만큼 만들기 쉬워지고 테스트는 다시 코드의 품질을 높여주고 리팩토링과 개선에 대한 용기를 주기도 할 것이다.



[작성중]