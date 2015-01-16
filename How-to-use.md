This page contains a list of various testing scenarios implemented with CDI BeanTesting.

**Note: Importstatements are intentionally missing.**

### Provide a mock instance

As already described in the [Getting-started](https://github.com/NovaTecConsulting/BeanTest/wiki/Getting-started) section, depending on your project configuration it could occur that certain bean definitions are not directly injectable by the CDI BeanContainer e.g. @Remote view beans.
For that purpose you can provide mock instances via CDI producer methods/fields for successful test execution.

```java
public class MockProvider {
  @Produces static final Service service = mock(Service);
}
```

### Testing the persistence layer (JPQL Queries, Bean Validation constraints)



### How to test Interceptors

### Testing services backed by CDI Events