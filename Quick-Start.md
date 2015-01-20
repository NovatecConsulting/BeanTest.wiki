This section makes you quickly comfortable with the concepts and the API design of CDI BeanTesting.

## Requirements

* Minimum [JDK 6](http://www.oracle.com/technetwork/java/javase/downloads/index.html)
* [Maven 3](http://maven.apache.org/download.cgi)

## Getting Binaries

In order to add CDI BeanTesting to a Maven-based project, put the following snippets to your pom.xml file

Novatec Maven Repository

```xml
    <repository>
       <id>Novatec</id>
       <name>Novatec Repository</name>
       <url>http://repository.novatec-gmbh.de/content/repositories/novatec</url>
    </repository>
```
CDI BeanTesting Dependency
```xml
     <dependency>
      <groupId>info.novatec</groupId>
      <artifactId>bean-test</artifactId>
      <version>{currentVersion}</version>
      <scope>test</scope>
    </dependency>
```
Alternatively, binaries can also be found at
<http://repository.novatec-gmbh.de/content/repositories/novatec/info/novatec/bean-test/>

## Configuration

There are just a few things which need be to configured.

1. Create an empty beans.xml file (marker file for the CDI Bean container) under 'src/test/resources/META-INF'.
2. Created a persistence.xml file in 'src/test/resources/META-INF'.
3. Create a persistence unit called "beanTestPU" in the created persistence.xml file.

## Write a CDI Beantest
**Note: Import statements are intentionally missing.**

First things first. Lets create a simple component:

```java
public class ServiceOfWisdom {
  @Inject Instance<String> answer;

  public String getAnswer() {
     return answer.get();
  }
}

public class AnswerProducer {
  @Produces final static String answer = "42"; 
}
```
Now create a JUnit test class for the service:
```java
public class TestServiceOfWisdom extends BaseBeanTest {
  
  @Test
  public void test_if_service_is_successfully_injected() {
    ServiceOfWisdom service = getBean(ServiceOfWisdom.class);
    assertThat(service, is(notNullValue()));
    assertThat(service.getAnswer(), is("42"));
  }
}
```

## Run the test

You can either run the test as commonly practised in your favourite IDE as a normal JUnit test or via Maven.

![](http://i.imgur.com/kJgwvA9.png)

## Debug the test

CDI BeanTesting provides straightforward debugging functionality. 

![](http://i.imgur.com/wvwGMYq.png)