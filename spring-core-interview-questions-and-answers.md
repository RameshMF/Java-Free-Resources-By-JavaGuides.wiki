# What is the Spring Framework?
In short, Spring is an Integration Framework for developing Enterprise Applications easily.

Spring framework simplifies the complexity of enterprise applications because it uses Java beans to implement enterprise applications that were previously possible only with enterprise beans.

Spring is an Open Source framework, developed by Rod Johnson.

Read more at https://www.javaguides.net/2018/06/spring-framework-overview.html

# What are the benefits of using Spring?
Spring targets to make Java EE development easier. Here are the advantages of using it:

* Lightweight: Lightweight development with Java POJOs.
* Inversion of Control (IoC): Spring container takes care of wiring dependencies of various objects, instead of creating or looking for dependent objects
* Aspect Oriented Programming (AOP): Spring supports AOP to separate business logic from system services
* IoC container: it manages Spring Bean life cycle and projects specific configurations
* MVC framework: that is used to create web applications or RESTful web services, capable of returning XML/JSON responses
* Transaction management: reduces the amount of boiler-plate code in JDBC operations, file uploading, etc., either by using Java annotations or by Spring Bean XML configuration file
* Exception Handling: Spring provides a convenient API for translating technology-specific exceptions into unchecked exceptions
# What is Dependency Injection?

Dependency Injection, an aspect of Inversion of Control (IoC), is a general concept stating that you do not create your objects manually but instead describe how they should be created. An IoC container will instantiate required classes if needed.

From Spring documentation - Dependency injection (DI) is a process whereby objects define their dependencies, that is, the other objects they work with, only through constructor arguments, arguments to a factory method, or properties that are set on the object instance after it is constructed or returned from a factory method. The container then injects those dependencies when it creates the bean. This process is fundamentally the inverse, hence the name Inversion of Control (IoC), of the bean itself controlling the instantiation or location of its dependencies on its own by using direct construction of classes, or the Service Locator pattern.

# How do we implement DI in Spring Framework?
There are three ways we can do a spring configuration:
* XML-based configuration
* Annotation-based configuration
* Java-based configuration

We can use the above configurations to implement DI in spring applications.
For better understanding, please read https://www.javaguides.net/2018/06/guide-to-dependency-injection-in-spring.html article.
# How can we inject beans in Spring?
Spring provides different options to inject beans:
1. Setter-based Injection
1. Constructor-based Injection
1. Field-based Injection
The configuration can be done using XML files or annotations or Java configuration.
Read more about setter-based injection at http://www.javaguides.net/2018/06/spring-dependency-injection-via-setter.html.
Read more about constructor-based injection at https://www.javaguides.net/2018/06/spring-dependency-injection-via.html

# What is the Spring IOC container?
The Spring container is responsible for instantiating, configuring, and assembling the Spring beans. The container gets its instructions on what objects to instantiate, configure, and assemble by reading configuration metadata. The configuration metadata is represented in XML, Java annotations, or Java code. It lets you express the objects that compose your application and the rich interdependencies between those objects.

Read more at https://www.javaguides.net/2018/10/spring-ioc-container-overview.html

# What are the responsibilities of the Spring IOC Container?
The responsibilities of the IOC container are:
* Instantiating the bean
* Wiring the beans together
* Configuring the beans
* Managing the bean’s entire life-cycle

Read more at https://www.javaguides.net/2018/10/spring-ioc-container-overview.html

# What are the Advantages of Dependency Injection?
* Decoupling: Code is cleaner with the DI principle and decoupling is more effective when objects are provided with their dependencies.
* Easier to test: As such, your classes become easier to test, in particular when the dependencies are on interfaces or abstract base classes, which allow for stub or mock implementations to be used in unit tests.

# How to Create a Spring Container?
Spring provides many ApplicationContext interface implementations that we use are:

* AnnotationConfigApplicationContext: If we are using Spring in standalone Java applications and using annotations for Configuration, then we can use this to initialize the container and get the bean objects.
* ClassPathXmlApplicationContext: If we have spring bean configuration XML file in a standalone application, then we can use this class to load the file and get the container object.
* FileSystemXmlApplicationContext: This is similar to ClassPathXmlApplicationContext except that the XML configuration file can be loaded from anywhere in the file system.

AnnotationConfigWebApplicationContext and XmlWebApplicationContext for web applications.

Let's write a code to create Spring container:
```java
ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml");
```
Note that we are supplying configuration metadata via applicationContext.xml file(XML-based configuration).
```java
AnnotationConfigApplicationContext  context = new AnnotationConfigApplicationContext(AppConfig.class);
```
# How to Retrieve Bean from Spring Container?
Both BeanFactory and ApplicationContext interface provides a getBean() method to retrieve bean from the spring container.

ApplicationContext getBean() Example:
```java
ApplicationContext context = new ClassPathXmlApplicationContext("applicationContext.xml"); 
HelloWorld obj = (HelloWorld) context.getBean("helloWorld");
```
BeanFactory getBean() Example:
```java
XmlBeanFactory factory = new XmlBeanFactory (new ClassPathResource("beans.xml")); 
HelloWorld obj = (HelloWorld) factory.getBean("helloWorld"); 
```
# What are the different types of dependency injections in spring?
Constructor-based DI is accomplished by the container invoking a constructor with a number of arguments, each representing a dependency.
In the below diagram, the highlighted code shows a Constructor-based dependency injection example.

Setter-based DI is accomplished by the container calling setter methods on your beans after invoking a no-argument constructor or no-argument static factory method to instantiate your bean.

In the below diagram, the highlighted part shows the setter-based dependency injection.

# When to Use Constructor-based and setter-based DI in Spring?
# What is the difference between BeanFactory and ApplicationContext in Spring framework?
# What is a Spring Bean?
The Spring Beans are Java Objects that are initialized by the Spring IoC container.
# What is the default bean scope in Spring framework?
By default, a Spring Bean is initialized as a singleton.

# Are singleton beans thread-safe?
No, singleton beans are not thread-safe, as thread safety is about execution, whereas the singleton is a design pattern focusing on creation. Thread safety depends only on the bean implementation itself.

# What are different scopes of Spring Bean?
Spring Framework supports the following bean scopes :
* singleton: (Default) Scopes a single bean definition to a single object instance per Spring IoC container.
* prototype: Scopes a single bean definition to any number of object instances.
* request: Scopes a single bean definition to the lifecycle of a single HTTP request; that is, each HTTP request has its own instance of a bean created off the back of a single bean definition. Only valid in the context of a web-aware Spring ApplicationContext.
* session: Scopes a single bean definition to the lifecycle of an HTTP Session. Only valid in the context of a web-aware Spring ApplicationContext.
* application: Scopes a single bean definition to the lifecycle of a ServletContext. Only valid in the context of a web-aware Spring ApplicationContext.
* WebSocket: Scopes a single bean definition to the lifecycle of a WebSocket. Only valid in the context of a web-aware Spring ApplicationContext.

Read more at https://www.javaguides.net/2018/06/guide-to-spring-bean-scopes.html

