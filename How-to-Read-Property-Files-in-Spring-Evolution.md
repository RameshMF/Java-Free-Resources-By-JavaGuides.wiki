As an example of how the namespaces help simplify configuration, let’s take a simple operation: reading properties from a file. Here is how properties can be read from a file using the bean namespace:
```xml
<beans
    xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
 xsi:schemaLocation="http://www.springframework.org/schema/beans
 http://www.springframework.org/schema/beans/spring-beans.xsd">
    <!-- reading the properties, Spring infrastructure bean is exposed -->
    <bean
 class="org.springframework.beans.factory.config.PropertyPlaceholderConfigurer">
        <property name="locations" value="classpath:db/datasource.properties"/>
    </bean>
    <!-- here the values are injected into a datasource -->
    <bean id="dataSource1"
 class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="${driverClassName}"/>
        <property name="url" value="${url}"/>
        <property name="username" value="${username}"/>
        <property name="password" value="${password}"/>
    </bean>
</beans>
```
Here is how properties can be read from a file using the context namespace:
```xml
<beans
    xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:context="http://www.springframework.org/schema/context"
 xsi:schemaLocation="http://www.springframework.org/schema/beans
 http://www.springframework.org/schema/beans/spring-beans.xsd
 http://www.springframework.org/schema/context
 http://www.springframework.org/schema/context/spring-context.xsd">
    <!-- Spring infrastructure is not visible anymore -->
    <context:property-placeholder location="classpath:db/datasource.properties" />
    <!-- here the values are injected into a datasource -->
    <bean id="dataSource2"
 class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="${driverClassName}"/>
        <property name="url" value="${url}"/>
        <property name="username" value="${username}"/>
        <property name="password" value="${password}"/>
    </bean>
</beans>
```
Here is how properties can be read from a file using the util namespace:
```xml
<?xml version="1.0" encoding="UTF-8"?>
<beans
    xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:util="http://www.springframework.org/schema/util"
 xsi:schemaLocation="http://www.springframework.org/schema/beans
 http://www.springframework.org/schema/beans/spring-beans.xsd
 http://www.springframework.org/schema/util
 http://www.springframework.org/schema/util/spring-util.xsd">
    <!-- Spring infrastructure is not visible anymore -->
    <util:properties id="dbProp" location="classpath:db/datasource.properties"/>
    <bean id="dataSource3"
 class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="driverClassName" value="#{dbProp.driverClassName}"/>
        <property name="url" value="#{dbProp.url}"/>
        <property name="username" value="#{dbProp.username}"/>
        <property name="password" value="#{dbProp.password}"/>
    </bean>
</beans>
```
The advantage of using the util namespace is that the properties are loaded in a java.util. Properties object named dbProp that can be used in other beans’ configurations. In order to access those values and inject them into other beans, SpEl is needed, which is why the values are injected using #{}, which is typical SpEL syntax to access a property of an object; basically, #{dbProp.url} is equivalent to dbProp.getProperty("url").

We were taught three methods of reading properties from files using Spring. There is a fourth one. Using Java Configurations and annotations,the same thing looks like this:
```java
import javax.sql.DataSource;
import java.sql.SQLException;
@Configuration
@PropertySource("classpath:db/datasource.properties")
public class DataSourceConfig {
    @Value("${driverClassName}")
    private String driverClassName;
    @Value("${url}")
    private String url;
    @Value("${username}")
    private String username;
    @Value("${password}")
    private String password;
    @Bean
    public DataSource dataSource() throws SQLException {
        DriverManagerDataSource ds = new DriverManagerDataSource();
        ds.setDriverClassName(driverClassName);
        ds.setUrl(url);
        ds.setUsername(username);
        ds.setPassword(password);
        return ds;
    }
    // needed to resolve the properties injected with @Value
    @Bean
    public static PropertySourcesPlaceholderConfigurer
    propertySourcesPlaceholderConfigurer() {
        return new PropertySourcesPlaceholderConfigurer();
    }
}
```