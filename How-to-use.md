This page contains a list of various testing scenarios implemented with CDI BeanTesting.

**Note: Importstatements are intentionally missing.**

### Provide a mock instance

As already described in the [Getting started](https://github.com/NovaTecConsulting/BeanTest/wiki/Getting-started) section, depending on your project configuration it could occur that certain bean definitions are not directly injectable by the CDI BeanContainer e.g. @Remote view beans.
For that purpose you can provide mock instances via CDI producer methods/fields for a successful test execution. This technique is also useful, if you want to test only a certain number of components.

```java
public class MockProvider {
  @Produces static final Service service = mock(Service);
}
```

### Testing the persistence layer (JPQL queries & Bean Validation constraints)

How many times you simply wanted to test if a update in a JPQL query or custom defined BeanValidation constraint worked out as expected? That´s past now. With the help of CDI BeanTesting you can instantly (approx. unit test feedback level) test your changes. Better yet, you now can practise TDD !  
CDI BeanTesting already provides out-of-the-box transaction handling and Bean Validation functionalities.

**Sample entity definition including a Bean Validation constraint**

```java

@Entity
public class MyEntityWithConstraints {
    
  @Column(unique = true)
  private String uniqueValue;
}
```

**Testing the Bean Validation configuration**

```java
@Test(expected = PersistenceException.class)
public void shouldCauseExceptionBecuaseUniquenessViolation() {
   MyEJBService myEJBService = getBean(MyEJBService.class);
   MyEntityWithConstraints entity = new MyEntityWithConstraints("123");
   myEJBService.save(entity);
   entity = new MyEntityWithConstraints("123");
   myEJBService.save(entity);
   fail("Should have failed because uniqueness violation");
}
```

### How to test Interceptors

In normal unit testing there is no chance to test the successful Interceptor invocation respectively the action during the test execution. The reason for it are the missing container services, which are normally only provided by the Java EE Application server at runtime. Again CDI BeanTesting provides a convenient solution.

**Sample EJB and Interceptor constellation**
```java

public class InterceptorPersistingEntity {

    @Inject
    EntityManager entityManager;

    @AroundInvoke
    public Object handle(InvocationContext context) throws Exception {
        entityManager.persist(new MyEntity());
        return context.proceed();
    }
}

@Stateless
@Interceptors(value = InterceptorPersistingEntity.class)
public class EJBInterceptedByMultipleInterceptors {

    @PersistenceContext
    EntityManager entityManager;

    public void business() {}

    public int getPersistedEntitiesCount() {
        CriteriaQuery<MyEntity> createQuery = entityManager.getCriteriaBuilder().createQuery(MyEntity.class);
        Root<MyEntity> from = createQuery.from(MyEntity.class);
        CriteriaQuery<MyEntity> select = createQuery.select(from);
        return entityManager.createQuery(select).getResultList().size();
    }
```

**Testing the successful Interceptor invocation**

```java
@Test
public void business_service_call_should_invoke_surrounding_interceptors() {
   EJBInterceptedByMultipleInterceptors bean = getBean(EJBInterceptedByMultipleInterceptors.class);
   bean.business();
   assertThat(bean.getPersistedEntitiesCount(), is(2));
}

```
### Testing services backed by CDI Events

