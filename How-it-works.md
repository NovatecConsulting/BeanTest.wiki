_If you can't explain it simply, you don't understand it well enough._ - Albert Einstein

To put it simple: CDI BeanTesting is based on [CDI Extensions](https://docs.jboss.org/weld/reference/latest/en-US/html/extend.html) in order to convert EJB, MDB and EJB Interceptor beans to corresponding CDI counterparts. Doing such "transformation" allows to deploy EJB beans within a normal CDI Bean container e.g. [Weld-SE](http://weld.cdi-spec.org/).

**Visualisation of the CDI BeanTesting process**

![CDI BeanTesting process](http://imgur.com/MymUTjS.png)

**1.** The test execution of a CDI BeanTest occurs within the JUnit test environment. 'BaseBeanTest' is the main API for JUnit tests, which provides container services such as dependency injection.

**2.** 'BeanTestExtension' is the central component, which actually does the transformation of EJB beans to CDI counterparts. Once the transformed beans are deployed in the CDI BeanContainer (here Weld-SE), it is possible to inject and test them in normal JUnit tests classes.

**3.** CDI BeanTesting comes with a out of the box JPA transaction handler (using the component 'TransactionalInterceptor'). That means you can use transactions in normal JUnit tests.

***

For more information please have a look to the NovaTec [CDI BeanTesting Blog](http://blog.novatec-gmbh.de/unit-testing-jee-applications-cdi/)