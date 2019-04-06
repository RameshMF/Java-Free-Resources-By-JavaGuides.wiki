In this article, we will discuss steps to convert existing spring MVC web application into Spring boot web application.

# Steps
1. Add Spring boot parent starter
2. Add spring-boot-starter-web Dependency
3. Add Spring boot application entry point
4. Handling Hibernate/JPA dependency
5. Handling spring security dependency
6. Handling spring configuration files
7. Handling view technologies
8. Embedded Web Server
9. Deployable war file
10. Conclusion

## 1. Add Spring boot parent starter
The very first step is we need to setup project dependencies and spring boot made it very easy. As probably you know, all Spring Boot projects typically use spring-boot-starter-parent as the parent in pom.xml.

Add below spring-boot-starter-parent dependency to your pom.xml:
```xml
    <parent>
        <groupId>org.springframework.boot</groupId>
        <artifactId>spring-boot-starter-parent</artifactId>
        <version>2.0.4.RELEASE</version>
    </parent>
```
By setting the spring-boot-starter-parentas the parent, you are automatically adding following features to you Spring Boot application:

1. Dependency management – Spring Boot automatically takes care of the version for you.
2. Sensible Defaults
* Default Java version
* Source encoding
* Resource filtering etc.
3. Plugin management

Read more about spring-boot-starter-parent dependency at https://www.javaguides.net/2018/09/overview-of-spring-boot-starter-parent.html

## 2. Add spring-boot-starter-web Dependency
Spring Boot provides a starter for web applications that will bring in all the necessary dependencies. This means we can remove all the web-specific dependencies from the Spring framework and replace them with spring-boot-starter-web:
```xml
<dependency>
    <groupId>org.springframework.boot</groupId>
    <artifactId>spring-boot-starter-web</artifactId>
</dependency>
```
Since Spring Boot attempts to auto-configure an application whenever possible based on the classpath, adding this dependency will result in having the @EnableWebMvc annotation added to the main Application class, as well as setting up a DispatcherServlet bean.

If you had a WebApplicationInitializer class that sets up a DispatcherServlet, this is no longer necessary, nor is the @EnableWebMvc annotation.

## 3. Add Spring boot application entry point
Every spring boot application has an entry point Java class called Application or Main class with the public static void main(String[] args) method, which you can run to start the application:
```java
import org.springframework.boot.SpringApplication;

import org.springframework.boot.autoconfigure.SpringBootApplication;

@SpringBootApplication
public class Application {

    public static void main(String[] args) {
        SpringApplication.run(SpringBootCrudRestApplication.class, args);
    }
}
```
@SpringBootApplication is a convenience annotation that adds all of the following:
* @Configuration tags the class as a source of bean definitions for the application context.
* @EnableAutoConfiguration tells Spring Boot to start adding beans based on classpath settings, other beans, and various property settings.
* Normally you would add @EnableWebMvc for a Spring MVC app, but Spring Boot adds it automatically when it sees spring-webmvc on the classpath. This flags the application as a web application and activates key behaviors such as setting up a DispatcherServlet.
* @ComponentScan tells Spring to look for other components, configurations, and services in the hello package, allowing it to find the controllers.
The main() method uses Spring Boot’s SpringApplication.run() method to launch an application. Did you notice that there wasn’t a single line of XML? No web.xml file either. This web application is 100% pure Java and you didn’t have to deal with configuring any plumbing or infrastructure.

## 4. Handling Hibernate/JPA dependency


5. Handling spring security dependency
6. Handling spring configuration files
7. Handling view technologies
8. Embedded Web Server
9. Deployable war file
10. Conclusion