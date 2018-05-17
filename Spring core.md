# Spring core

# IOC

* BeanFactory: provides an advanced configuration mechanism capable of managing any type of object
* ApplicationContext: message resource handling (for use in internationalization), event publication; and application-layer specific contexts such as the WebApplicationContext for use in web applications. The Spring IoC container responsible for instantiating, configuring, and assembling
* Configuration metadata
    1. XML
    2. [Annotation-based configuration](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/core.html#beans-annotation-config)
    3. [Java-based configuration](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/core.html#beans-java)

* Resource
* BeanDefinition
    * class name: the actual implementation class
    * Bean behavioral configuration elements, which state how the bean should behave in the container. scope, lifecycle, callbacks, etc.
    * Collaborators or dependencies.
    * Other
* DefaultListableBeanFactory注册非spring实例化的bean，registerSingleton(..) and registerBeanDefinition(..)
* Id唯一，name为别名，可以为多个，使用,或\或空格；\<alias name="fromName" alias="toName"/>

## 实例化bean
1. 构造函数 默认构造函数
2. 静态工厂方法
    
    ```
    <bean id="clientService" class="examples.ClientService" factory-method="createInstance"/>
    public class ClientService {
        private static ClientService clientService = new ClientService();
        private ClientService() {}
        public static ClientService createInstance() {
            return clientService;
        }
    }
    ```
    
3. 工厂方法

    ```
    <bean id="serviceLocator" class="examples.DefaultServiceLocator"/>
    <bean id="clientService" factory-bean="serviceLocator" factory-method="createClientServiceInstance"/>
    <bean id="accountService" factory-bean="serviceLocator" factory-method="createAccountServiceInstance"/>
    
    public class DefaultServiceLocator {
        private static ClientService clientService = new ClientServiceImpl();
        private static AccountService accountService = new AccountServiceImpl();
        public ClientService createClientServiceInstance() {
            return clientService;
        }
        public AccountService createAccountServiceInstance() {
            return accountService;
        }
    }
    ```
    
## Dependencies

### 基于构造函数
1. 基于类型的参数
    
    ```
    package x.y;
    public class Foo {
        public Foo(Bar bar, Baz baz) {}
    }
    <beans>
        <bean id="foo" class="x.y.Foo">
            <constructor-arg ref="bar"/>
            <constructor-arg ref="baz"/>
        </bean>
        <bean id="bar" class="x.y.Bar"/>
        <bean id="baz" class="x.y.Baz"/>
    </beans>
    ```
    
2. 基于type的参数
    
    ```
    package examples;
    public class ExampleBean {
        // Number of years to calculate the Ultimate Answer
        private int years;
        // The Answer to Life, the Universe, and Everything
        private String ultimateAnswer;
        public ExampleBean(int years, String ultimateAnswer) {
            this.years = years;
            this.ultimateAnswer = ultimateAnswer;
        }
    }
    <bean id="exampleBean" class="examples.ExampleBean">
        <constructor-arg type="int" value="7500000"/>
        <constructor-arg type="java.lang.String" value="42"/>
    </bean>
    ```
    
3. 基于index的参数

    ```
    <bean id="exampleBean" class="examples.ExampleBean">
        <constructor-arg index="0" value="7500000"/>
        <constructor-arg index="1" value="42"/>
    </bean>
    ```
    
4. 基于name的参数 ~~另外还有debug模式(debug flag)不需要注解~~

    ```
    <bean id="exampleBean" class="examples.ExampleBean">
        <constructor-arg name="years" value="7500000"/>
        <constructor-arg name="ultimateAnswer" value="42"/>
    </bean>
    
    package examples;
    public class ExampleBean {
        // Fields omitted
        @ConstructorProperties({"years", "ultimateAnswer"})
        public ExampleBean(int years, String ultimateAnswer) {
            this.years = years;
            this.ultimateAnswer = ultimateAnswer;
        }
    }
    ``` 
    
### 基于setter
1. 在调用了无参构造函数或者无参的静态factory方法之后，调用set方法
2. 建议使用构造函数指定必须的依赖，使用setter指定可选的依赖，当然也可以通过@Required注解指定该成员变量是必须的
3. Setter方式用在可选的依赖上，可以指定合理的默认值，否则，需要在有调用的地方做非空判断。Setter方式的一个好处是晚一点重新设置或者注入依赖。

### list, set, map, 和props
```
<bean id="moreComplexObject" class="example.ComplexObject">
    <!-- results in a setAdminEmails(java.util.Properties) call -->
    <property name="adminEmails">
        <props>
            <prop key="administrator">administrator@example.org</prop>
            <prop key="support">support@example.org</prop>
            <prop key="development">development@example.org</prop>
        </props>
    </property>
    <!-- results in a setSomeList(java.util.List) call -->
    <property name="someList">
        <list>
            <value>a list element followed by a reference</value>
            <ref bean="myDataSource" />
        </list>
    </property>
    <!-- results in a setSomeMap(java.util.Map) call -->
    <property name="someMap">
        <map>
            <entry key="an entry" value="just some string"/>
            <entry key ="a ref" value-ref="myDataSource"/>
        </map>
    </property>
    <!-- results in a setSomeSet(java.util.Set) call -->
    <property name="someSet">
        <set>
            <value>just some string</value>
            <ref bean="myDataSource" />
        </set>
    </property>
</bean>
```
map的key和value，或者list，set的value可以为以下的元素：
```bean | ref | idref | list | set | map | props | value | null```

### p 命名空间
```
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:p="http://www.springframework.org/schema/p"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">

    <bean name="john-classic" class="com.example.Person">
        <property name="name" value="John Doe"/>
        <property name="spouse" ref="jane"/>
    </bean>

    <bean name="john-modern"
        class="com.example.Person"
        p:name="John Doe"
        p:spouse-ref="jane"/>

    <bean name="jane" class="com.example.Person">
        <property name="name" value="Jane Doe"/>
    </bean>
</beans>
```
### c 命名空间
```
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:c="http://www.springframework.org/schema/c"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd">
    <bean id="bar" class="x.y.Bar"/>
    <bean id="baz" class="x.y.Baz"/>

    <!-- traditional declaration -->
    <bean id="foo" class="x.y.Foo">
        <constructor-arg ref="bar"/>
        <constructor-arg ref="baz"/>
        <constructor-arg value="foo@bar.com"/>
    </bean>
    <!-- c-namespace declaration -->
    <bean id="foo" class="x.y.Foo" c:bar-ref="bar" c:baz-ref="baz" c:email="foo@bar.com"/>
</beans>
```

### Depends-on
可以让depends-on的bean在beanOne使用依赖前初始化，并且destory的时候先destroy依赖的bean

```
<bean id="beanOne" class="ExampleBean" depends-on="manager,accountDao">
    <property name="manager" ref="manager" />
</bean>
<bean id="manager" class="ManagerBean" />
<bean id="accountDao" class="x.y.jdbc.JdbcAccountDao" />
```
### Lazy-init 
可以让singleton的bean在第一次请求时创建bean，而不是默认的初始化容器时就创建

```
<bean id="lazy" class="com.foo.ExpensiveToCreateBean" lazy-init="true"/>
<bean name="not.lazy" class="com.foo.AnotherBean"/>
```


```
<beans default-lazy-init="true">
    <!-- no beans will be pre-instantiated... -->
</beans>
```

## Scope
### Request & Session scoped injected to singleton

将比singleton生命周期短的bean注入到singleton的bean里需要使用scope代理

```
<bean id="userPreferences" class="com.foo.UserPreferences" scope="session">
    <aop:scoped-proxy/>
</bean>
<bean id="userManager" class="com.foo.UserManager">
    <property name="userPreferences" ref="userPreferences"/>
</bean>
```
上面不需要object实现接口，如果实现接口了可以使用jdk实现代理

```
<!-- DefaultUserPreferences implements the UserPreferences interface -->
<bean id="userPreferences" class="com.foo.DefaultUserPreferences" scope="session">
    <aop:scoped-proxy proxy-target-class="false"/>
</bean>

<bean id="userManager" class="com.foo.UserManager">
    <property name="userPreferences" ref="userPreferences"/>
</bean>
```
## Customizing the nature of a bean
### BeanPostProcessor
Internally, the Spring Framework uses BeanPostProcessor implementations to process any callback interfaces it can find and call the appropriate methods. If you need custom features or other lifecycle behavior Spring does not offer out-of-the-box, you can implement a BeanPostProcessor yourself. 

### Startup and shutdown callbacks
The Lifecycle interface defines the essential methods for any object that has its own lifecycle requirements. Spring will cascade those calls to all Lifecycle implementations defined within that context. It does this by delegating to a LifecycleProcessor

```
public interface Lifecycle {
    void start();
    void stop();
    boolean isRunning();
}
public interface LifecycleProcessor extends Lifecycle {
    void onRefresh();
    void onClose();
}
public interface Phased {
    int getPhase();
}
public interface SmartLifecycle extends Lifecycle, Phased {
    boolean isAutoStartup();
    void stop(Runnable callback);
}
```

```
<bean id="lifecycleProcessor" class="org.springframework.context.support.DefaultLifecycleProcessor">
    <!-- timeout value in milliseconds -->
    <property name="timeoutPerShutdownPhase" value="10000"/>
</bean>
```

```
import org.springframework.context.ConfigurableApplicationContext;
import org.springframework.context.support.ClassPathXmlApplicationContext;

public final class Boot {
    public static void main(final String[] args) throws Exception {
        ConfigurableApplicationContext ctx = new ClassPathXmlApplicationContext("beans.xml");
        // add a shutdown hook for the above context...
        //ensures a graceful shutdown and calls the relevant destroy methods on your singleton beans so that all resources are released
        ctx.registerShutdownHook();
        // app runs here...
        // main method exits, hook is called prior to the app shutting down...
    }
}
```


### Aware interfaces

| Name | Injected Dependency | Explained in…​ |
| --- | --- | --- |
| ApplicationContextAware | Declaring ApplicationContext | [ApplicationContextAware and BeanNameAware](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/core.html#beans-factory-aware) |
| ApplicationEventPublisherAware | Event publisher of the enclosing ApplicationContext| [Additional capabilities of the ApplicationContext](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/core.html#context-introduction)|
| BeanClassLoaderAware | Class loader used to load the bean classes. |[Instantiating beans](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/core.html#beans-factory-class) |
| BeanFactoryAware | Declaring BeanFactory | [ApplicationContextAware and BeanNameAware](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/core.html#beans-factory-aware) |
| BeanNameAware | Name of the declaring bean | [ApplicationContextAware and BeanNameAware](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/core.html#beans-factory-aware) |
| BootstrapContextAware | Resource adapter BootstrapContext the container runs in. Typically available only in JCA aware ApplicationContexts | [JCA CCI](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/integration.html#cci) |
| LoadTimeWeaverAware | Defined *weaver* for processing class definition at load time | [Load-time weaving with AspectJ in the Spring Framework](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/core.html#aop-aj-ltw) |
| MessageSourceAware | Configured strategy for resolving messages (with support for parametrization and internationalization) | [Additional capabilities of the ApplicationContext](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/core.html#context-introduction)|
| NotificationPublisherAware | Spring JMX notification publisher | [Notifications](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/integration.html#jmx-notifications) |
| ResourceLoaderAware | Configured loader for low-level access to resources | [Resources](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/core.html#resources) |
| ServletConfigAware | Current ServletConfig the container runs in. Valid only in a web-aware Spring ApplicationContext | [Spring MVC](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/web.html#mvc)|
| ServletContextAware | Current ServletContext the container runs in. Valid only in a web-aware Spring ApplicationContext | [Spring MVC](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/web.html#mvc) |

## Bean definition inheritance
```
<bean id="inheritedTestBean" abstract="true"
        class="org.springframework.beans.TestBean">
    <property name="name" value="parent"/>
    <property name="age" value="1"/>
</bean>
<bean id="inheritsWithDifferentClass"
        class="org.springframework.beans.DerivedTestBean"
        parent="inheritedTestBean" init-method="initialize">
    <property name="name" value="override"/>
    <!-- the age property value of 1 will be inherited from parent -->
</bean>

<bean id="inheritedTestBeanWithoutClass" abstract="true">
    <property name="name" value="parent"/>
    <property name="age" value="1"/>
</bean>

<bean id="inheritsWithClass" class="org.springframework.beans.DerivedTestBean"
        parent="inheritedTestBeanWithoutClass" init-method="initialize">
    <property name="name" value="override"/>
    <!-- age will inherit the value of 1 from the parent bean definition-->
</bean>
```
## Container Extension Points
### BeanPostProcessor 
* 每个bean实例化后调用BeanPostProcessor，调用afterPropertiesSet和init方法前。可以用在将一个bean使用proxy bean替代，比如AOP场景
* ConfigurableBeanFactory 实现了BeanPostProcessor的bean可以被容器自动检测到，也可以通过ConfigurableBeanFactory的addBeanPostProcessor手动添加processor。这种方式可以在注册前根据条件操作或者复制bean post processors时使用。手动添加的BeanPostProcessor将被忽略掉Ordered接口，顺序是注册时的顺序，并且在自动检测的processor之前调用
* BeanPostProcessor是Application startup的一个特殊阶段，需要注意aop
* 如果BeanPostProcessor使用了autowiring或者@Resource（Resource找不到名字的时候将按照类型获取）依赖的bean，这些bean将在type-matching search的时候可能被访问。使得这些bean的auto-proxying或者其他方式的post-processing失效。
* **RequiredAnnotationBeanPostProcessor**

### BeanFactoryPostProcessor 可以修改BeanDefinition
* PropertyPlaceholderConfigurer
* PropertyOverrideConfigurer

### FactoryBean 
通过&Beanname可以获取Facotry Bean本身

## Annotation config
通过以下的类进行annotation的解析

* [AutowiredAnnotationBeanPostProcessor](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/beans/factory/annotation/AutowiredAnnotationBeanPostProcessor.html)
* [CommonAnnotationBeanPostProcessor](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/context/annotation/CommonAnnotationBeanPostProcessor.html)
* [PersistenceAnnotationBeanPostProcessor](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/orm/jpa/support/PersistenceAnnotationBeanPostProcessor.html)
* [RequiredAnnotationBeanPostProcessor](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/beans/factory/annotation/RequiredAnnotationBeanPostProcessor.html)

常用注解

### Required 
在配置阶段依赖的property需要被populated，如果没有populated则会报出异常
### Autowired 

    ```
    public class MovieRecommender {
        private final CustomerPreferenceDao customerPreferenceDao;
        //构造函数方式
        @Autowired
        public MovieRecommender(CustomerPreferenceDao customerPreferenceDao) {
            this.customerPreferenceDao = customerPreferenceDao;
        }
        
        //setter方式
        private MovieFinder movieFinder;
        @Autowired
        public void setMovieFinder(MovieFinder movieFinder) {
            this.movieFinder = movieFinder;
        }
        
        //method方式
        private MovieCatalog movieCatalog;
        private CustomerPreferenceDao customerPreferenceDao;
        @Autowired
        public void prepare(MovieCatalog movieCatalog,
                CustomerPreferenceDao customerPreferenceDao) {
            this.movieCatalog = movieCatalog;
            this.customerPreferenceDao = customerPreferenceDao;
        }
        
        //field方式
        @Autowired
        private MovieCatalog movieCatalog;
        
        //field 引入容器里所有指定类型的bean
        @Autowired
        private MovieCatalog[] movieCatalogs;
        
        //构造函数方式 引入容器里所有指定类型的bean
        private Set<MovieCatalog> movieCatalogs;
        @Autowired
        public void setMovieCatalogs(Set<MovieCatalog> movieCatalogs) {
            this.movieCatalogs = movieCatalogs;
        }
        
        //还可以支持map，map的key是bean的name
        private Map<String, MovieCatalog> movieCatalogs;
        @Autowired
        public void setMovieCatalogs(Map<String, MovieCatalog> movieCatalogs) {
            this.movieCatalogs = movieCatalogs;
        }
        
        //还可以用Java 8里的Optional表示非必需的依赖
        @Autowired
        public void setMovieFinder(Optional<MovieFinder> movieFinder) {
            ...
        }
        
        //用Spring Framework 5.0的Nullable注解表示非必需
        @Autowired
        public void setMovieFinder(@Nullable MovieFinder movieFinder) {
            ...
        }
        
    }    
    ```
    > 引入指定类型的所有bean，注入的顺序可以通过实现Ordered接口，@Order，@Priority方式设定，   但其不影响singleton的bean启动顺序。
    > @Priority不能同时和@Bean共用，因为@Priority不能在方法上使用，可以用@Order，@Primary结合的方式替代。
    > Autowired比Required方便的一点是可以使用required属性，表示非必需的field
    > 对于构造函数时候Autowired的，只能有一个构造函数使用required=true，多个构造函数使用required=false。在多个构造函数里，使用贪婪方式匹配构造函数，即当前能注入的依赖最多的构造函数将被使用，通常就是参数最多的构造函数
    >Autowired可以依赖容器里的接口：BeanFactory, ApplicationContext, Environment, ResourceLoader, ApplicationEventPublisher, and MessageSource；也可以是其实现类比如ConfigurableApplicationContext 或 ResourcePatternResolver
    > @Autowired, @Inject, @Resource, and @Value 这些注解是通过BeanPostProcessor来实现的，换句话说，你不能在你的BeanPostProcessor or BeanFactoryPostProcessor里使用这些注解，只能通过xml的方式完成

### Primary
当autowired根据type找到多个bean时，如果有bean使用了primary注解或者设置，则该bean将被注入。

```
@Configuration
public class MovieConfiguration {
    @Bean
    @Primary
    public MovieCatalog firstMovieCatalog() { ... }
    @Bean
    public MovieCatalog secondMovieCatalog() { ... }
}
```    
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:context="http://www.springframework.org/schema/context"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd">
    <context:annotation-config/>
    <bean class="example.SimpleMovieCatalog" primary="true">
        <!-- inject any dependencies required by this bean -->
    </bean>
    <bean class="example.SimpleMovieCatalog">
        <!-- inject any dependencies required by this bean -->
    </bean>
    <bean id="movieRecommender" class="example.MovieRecommender"/>
</beans>
```

### Qualifier
当有多个type类型的bean，使用Autowired，如果搭配使用了Qualifier注解，将注入bean的id为Qualifier指定的bean。

```
public class MovieRecommender {
    @Autowired
    @Qualifier("main")
    private MovieCatalog movieCatalog;
    // ...
}
public class MovieRecommender {
    private MovieCatalog movieCatalog;
    private CustomerPreferenceDao customerPreferenceDao;
    @Autowired
    public void prepare(@Qualifier("main")MovieCatalog movieCatalog,
            CustomerPreferenceDao customerPreferenceDao) {
        this.movieCatalog = movieCatalog;
        this.customerPreferenceDao = customerPreferenceDao;
    }
}
```
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:context="http://www.springframework.org/schema/context"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd">
    <context:annotation-config/>
    <bean class="example.SimpleMovieCatalog">
        <qualifier value="main"/>
        <!-- inject any dependencies required by this bean -->
    </bean>
    <bean class="example.SimpleMovieCatalog">
        <qualifier value="action"/>
        <!-- inject any dependencies required by this bean -->
    </bean>
    <bean id="movieRecommender" class="example.MovieRecommender"/>
</beans>
```
> Autowired会将field的名字或者方法的参数名作为Qualifier的fallback，也就是说如果没有设置其他Qualifier则按照field名或者参数名注入
> 如果注入的是collection类型，如果设置了Qualifier，则Qualifier可以作过滤，比如有10个xxx类型的bean，如果有3个bean设置了Qualifier为action，则注入这3个bean
> 因为Autowired可以按照type类型匹配所以Autowired在注解方法时可以支持多个参数，而Resource就只能支持1个参数，因为Resource只能按照名字匹配
> 自引用。Autowired按照类型引用，可以引用与自己本身一样类型的bean，自己这个bean是最低优先级，其他bean比自己bean优先。自引用的一个场景是在bean的另一个方法使用aop比如事务的情况，如果不做注入二次调用的方法是不会执行事务的。当然也可以用Resource

### 自定义Qualifier
```
@Target({ElementType.FIELD, ElementType.PARAMETER})
@Retention(RetentionPolicy.RUNTIME)
@Qualifier
public @interface Genre {
    String value();
}
public class MovieRecommender {
    @Autowired
    @Genre("Action")
    private MovieCatalog actionCatalog;
    private MovieCatalog comedyCatalog;
    @Autowired
    public void setComedyCatalog(@Genre("Comedy") MovieCatalog comedyCatalog) {
        this.comedyCatalog = comedyCatalog;
    }
}
```
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:context="http://www.springframework.org/schema/context"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd">
    <context:annotation-config/>
    <bean class="example.SimpleMovieCatalog">
        <qualifier type="Genre" value="Action"/>
        <!-- inject any dependencies required by this bean -->
    </bean>
    <bean class="example.SimpleMovieCatalog">
        <qualifier type="example.Genre" value="Comedy"/>
        <!-- inject any dependencies required by this bean -->
    </bean>
    <bean id="movieRecommender" class="example.MovieRecommender"/>
</beans>
```
使用自定义的Qualifier，可以定义参数，或者省略value实现更具有定制化的Qualifier

1. 没有参数的Qualifier

    ```
    @Target({ElementType.FIELD, ElementType.PARAMETER})
    @Retention(RetentionPolicy.RUNTIME)
    @Qualifier
    public @interface Offline {
    }
    public class MovieRecommender {
        @Autowired
        @Offline
        private MovieCatalog offlineCatalog;
    }
    ```
    ```
    <bean class="example.SimpleMovieCatalog">
        <qualifier type="Offline"/>
        <!-- inject any dependencies required by this bean -->
    </bean>
    ```
    
2. 多个参数的Qualifier

    ```
    @Target({ElementType.FIELD, ElementType.PARAMETER})
    @Retention(RetentionPolicy.RUNTIME)
    @Qualifier
    public @interface MovieQualifier {
        String genre();
        Format format();
    }
    public enum Format {
        VHS, DVD, BLURAY
    }
    public class MovieRecommender {
        @Autowired
        @MovieQualifier(format=Format.VHS, genre="Action")
        private MovieCatalog actionVhsCatalog;
        @Autowired
        @MovieQualifier(format=Format.VHS, genre="Comedy")
        private MovieCatalog comedyVhsCatalog;
        @Autowired
        @MovieQualifier(format=Format.DVD, genre="Action")
        private MovieCatalog actionDvdCatalog;
        @Autowired
        @MovieQualifier(format=Format.BLURAY, genre="Comedy")
        private MovieCatalog comedyBluRayCatalog;
    }
    ```
    可使用meta方式设置Qualifier的配置
    
    ```
    <?xml version="1.0" encoding="UTF-8"?>
    <beans xmlns="http://www.springframework.org/schema/beans"
        xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
        xmlns:context="http://www.springframework.org/schema/context"
        xsi:schemaLocation="http://www.springframework.org/schema/beans
            http://www.springframework.org/schema/beans/spring-beans.xsd
            http://www.springframework.org/schema/context
            http://www.springframework.org/schema/context/spring-context.xsd">
        <context:annotation-config/>
        <bean class="example.SimpleMovieCatalog">
            <qualifier type="MovieQualifier">
                <attribute key="format" value="VHS"/>
                <attribute key="genre" value="Action"/>
            </qualifier>
            <!-- inject any dependencies required by this bean -->
        </bean>
        <bean class="example.SimpleMovieCatalog">
            <qualifier type="MovieQualifier">
                <attribute key="format" value="VHS"/>
                <attribute key="genre" value="Comedy"/>
            </qualifier>
            <!-- inject any dependencies required by this bean -->
        </bean>
        <bean class="example.SimpleMovieCatalog">
            <meta key="format" value="DVD"/>
            <meta key="genre" value="Action"/>
            <!-- inject any dependencies required by this bean -->
        </bean>
        <bean class="example.SimpleMovieCatalog">
            <meta key="format" value="BLURAY"/>
            <meta key="genre" value="Comedy"/>
            <!-- inject any dependencies required by this bean -->
        </bean>
    </beans>
    ```
### 泛型Qualifier
```
@Configuration
public class MyConfiguration {
    @Bean
    public StringStore stringStore() {
        return new StringStore();
    }
    @Bean
    public IntegerStore integerStore() {
        return new IntegerStore();
    }
}
@Autowired
private Store<String> s1; // <String> qualifier, injects the stringStore bean
@Autowired
private Store<Integer> s2; // <Integer> qualifier, injects the integerStore bean
@Autowired
private List<Store<Integer>> s;
```

### CustomAutowireConfigurer
CustomAutowireConfigurer是个BeanFactoryPostProcessor，可以注册自己定义的qualifer注解类

```
<bean id="customAutowireConfigurer"
    class="org.springframework.beans.factory.annotation.CustomAutowireConfigurer">
    <property name="customQualifierTypes">
        <set>
            <value>example.CustomQualifier</value>
        </set>
    </property>
</bean>
```

AutowireCandidateResolver根据下面的顺序决定注入那个bean
1. autowire-candidate
2. beans的元素上的default-autowire-candidates
3. @Qualifier注解或者通过CustomAutowireConfigurer配置的自定义qualifier

### Resource
@Resource按照bean的name注入依赖。如果没有指定name，则按照field或者setter方法按照property的名字注入。如果都不匹配，则按照和autowired的方式，按照type注入依赖。

### @PostConstruct and @PreDestroy
CommonAnnotationBeanPostProcessor 不只是解析@Resource注解，并且解析PostConstruct和PreDestroy

## Classpath scanning and managed components
@Component
@Service
@Repository
@Controller

```
@Configuration
@ComponentScan(basePackages = "org.example")
public class AppConfig  {
    ...
}
```
```
<?xml version="1.0" encoding="UTF-8"?>
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:context="http://www.springframework.org/schema/context"
    xsi:schemaLocation="http://www.springframework.org/schema/beans
        http://www.springframework.org/schema/beans/spring-beans.xsd
        http://www.springframework.org/schema/context
        http://www.springframework.org/schema/context/spring-context.xsd">
    <context:component-scan base-package="org.example"/>
</beans>
```

> 通过<context:annotation-config/>的value设置为false将关闭注解检测

### 过滤扫描路径
|Filter Type|Example Expression|Description|
|---|---|---|
|annotation (default)|org.example.SomeAnnotation|An annotation to be present at the type level in target components.|
|assignable|org.example.SomeClass|A class (or interface) that the target components are assignable to (extend/implement).|
|aspectj|org.example..\*Service+|An AspectJ type expression to be matched by the target components.|
|regex|org\.example\.Default.*|A regex expression to be matched by the target components class names.|
|custom|org.example.MyTypeFilter|A custom implementation of the org.springframework.core.type .TypeFilter interface.|

```
@Configuration
@ComponentScan(basePackages = "org.example",
        includeFilters = @Filter(type = FilterType.REGEX, pattern = ".*Stub.*Repository"),
        excludeFilters = @Filter(Repository.class))
public class AppConfig {
    ...
}
```
```
<beans>
    <context:component-scan base-package="org.example">
        <context:include-filter type="regex"
                expression=".*Stub.*Repository"/>
        <context:exclude-filter type="annotation"
                expression="org.springframework.stereotype.Repository"/>
    </context:component-scan>
</beans>
```

> 让@Component, @Repository, @Service, @Controller注解失效
> <component-scan use-default-filters="false"/> 
> @ComponentScan(useDefaultFilters=false)


### 在Component中定义bean
```
@Component
public class FactoryMethodComponent {

    private static int i;

    @Bean
    @Qualifier("public")
    public TestBean publicInstance() {
        return new TestBean("publicInstance");
    }

    // use of a custom qualifier and autowiring of method parameters
    @Bean
    protected TestBean protectedInstance(
            @Qualifier("public") TestBean spouse,
            @Value("#{privateInstance.age}") String country) {
        TestBean tb = new TestBean("protectedInstance", 1);
        tb.setSpouse(spouse);
        tb.setCountry(country);
        return tb;
    }

    @Bean
    private TestBean privateInstance() {
        return new TestBean("privateInstance", i++);
    }

    @Bean
    @RequestScope
    public TestBean requestScopedInstance() {
        return new TestBean("requestScopedInstance", 3);
    }
}
```

>
> 在@Configuration里声明的bean将用cglib类代理处理，而普通的@Component不会。methods are not invoked with normal Java semantics but rather go through the container in order to provide the usual lifecycle management and proxying of Spring beans even when referring to other beans via programmatic calls to @Bean methods.
> You may declare @Bean methods as static, allowing for them to be called without creating their containing configuration class as an instance. This makes particular sense when defining post-processor beans, e.g. of type BeanFactoryPostProcessor or BeanPostProcessor, since such beans will get initialized early in the container lifecycle and should avoid triggering other parts of the configuration at that point.

> Note that calls to static @Bean methods will never get intercepted by the container, not even within @Configuration classes (see above). This is due to technical limitations: CGLIB subclassing can only override non-static methods. As a consequence, a direct call to another @Bean method will have standard Java semantics, resulting in an independent instance being returned straight from the factory method itself.
> The Java language visibility of @Bean methods does not have an immediate impact on the resulting bean definition in Spring’s container. You may freely declare your factory methods as you see fit in non-@Configuration classes and also for static methods anywhere. However, regular @Bean methods in @Configuration classes need to be overridable, i.e. they must not be declared as private or final.
> @Bean methods will also be discovered on base classes of a given component or configuration class, as well as on Java 8 default methods declared in interfaces implemented by the component or configuration class. This allows for a lot of flexibility in composing complex configuration arrangements, with even multiple inheritance being possible through Java 8 default methods as of Spring 4.2.
> Finally, note that a single class may hold multiple @Bean methods for the same bean, as an arrangement of multiple factory methods to use depending on available dependencies at runtime. This is the same algorithm as for choosing the "greediest" constructor or factory method in other configuration scenarios: The variant with the largest number of satisfiable dependencies will be picked at construction time, analogous to how the container selects between multiple @Autowired constructors.

### 命名自动检测的组件
默认情况下，如果stereotype annotation没有指定value则这类组件的bean将被BeanNameGenerator策略自动起名，规则就是小写第一个字母的名字。如果要修改起名的规则，可以实现一个无参构造函数的BeanNameGenerator类。按照如下配置：

```
@Configuration
@ComponentScan(basePackages = "org.example", nameGenerator = MyNameGenerator.class)
public class AppConfig {
    ...
}
```
```
<beans>
    <context:component-scan base-package="org.example"
        name-generator="org.example.MyNameGenerator" />
</beans>
```

### 自动检测组件的scope
```
@Scope("prototype")
@Repository
public class MovieFinderImpl implements MovieFinder {
    // ...
}
```
> 可以自定义ScopeMetadataResolver接口来做scope解析

```
@Configuration
@ComponentScan(basePackages = "org.example", scopeResolver = MyScopeResolver.class)
public class AppConfig {
    ...
}
```

```
<beans>
    <context:component-scan base-package="org.example" scope-resolver="org.example.MyScopeResolver"/>
</beans>
```

scope代理方式

```
@Configuration
@ComponentScan(basePackages = "org.example", scopedProxy = ScopedProxyMode.INTERFACES)
public class AppConfig {
    ...
}
```
```
<beans>
    <context:component-scan base-package="org.example" scoped-proxy="interfaces"/>
</beans>
```

### 生成组件index
如果有组件的index就可以加快component的扫描速度。在编译时利用注解processor生成index文件，结果将保存在META-INF/spring.components目录。

> index文件是编译时利用spring-context-indexer注解处理器来生成的，IDE里需要配置一下
> 如果已经存在index文件，spring将默认使用该文件index扫描。如果要忽略该index文件，则配置spring.index.ignore=true就好

```
<dependencies>
    <dependency>
        <groupId>org.springframework</groupId>
        <artifactId>spring-context-indexer</artifactId>
        <version>5.0.5.RELEASE</version>
        <optional>true</optional>
    </dependency>
</dependencies>
```

## JSR-330
|Spring|	javax.inject.*|javax.inject restrictions / comments|
|---|---|---|
|@Autowired|@Inject|@Inject has no 'required' attribute; can be used with Java 8’s Optional instead.|
|@Component|@Named / @ManagedBean|JSR-330 does not provide a composable model, just a way to identify named components.|
|@Scope("singleton")|@Singleton|The JSR-330 default scope is like Spring’s prototype. However, in order to keep it consistent with Spring’s general defaults, a JSR-330 bean declared in the Spring container is a singleton by default. In order to use a scope other than singleton, you should use Spring’s @Scope annotation. javax.inject also provides a @Scope annotation. Nevertheless, this one is only intended to be used for creating your own annotations.|
|@Qualifier|@Qualifier / @Named|javax.inject.Qualifier is just a meta-annotation for building custom qualifiers. Concrete String qualifiers (like Spring’s @Qualifier with a value) can be associated through javax.inject.Named.|
|@Value|-|no equivalent|
|@Required|-|no equivalent|
|@Lazy|-|no equivalent|
|ObjectFactory|Provider|javax.inject.Provider is a direct alternative to Spring’s ObjectFactory, just with a shorter get() method name. It can also be used in combination with Spring’s @Autowired or with non-annotated constructors and setter methods.|

## Java-based container configuration
> Unlike full @Configuration, lite @Bean methods cannot declare inter-bean dependencies. Instead, they operate on their containing component’s internal state and optionally on arguments that they may declare. Such an @Bean method should therefore not invoke other @Bean methods; each such method is literally just a factory method for a particular bean reference, without any special runtime semantics. The positive side-effect here is that no CGLIB subclassing has to be applied at runtime, so there are no limitations in terms of class design (i.e. the containing class may nevertheless be final etc).
> In common scenarios, @Bean methods are to be declared within @Configuration classes, ensuring that 'full' mode is always used and that cross-method references will therefore get redirected to the container’s lifecycle management. This will prevent the same @Bean method from accidentally being invoked through a regular Java call which helps to reduce subtle bugs that can be hard to track down when operating in 'lite' mode.
 
### 声明bean
```
@Configuration
public class AppConfig {

    @Bean
    public TransferService transferService() {
        return new TransferServiceImpl();
    }
}
```
> 
> 需要注意的是，@Bean声明时的返回值类型。如果有使用TransferServiceImpl类型依赖的bean，只能在依赖的singleton bean实例化的时候才可以获取到。也就是说如果上面的是懒加载的方式注入（@Lazy），在对singileton bean实例化的时候有通过TransferServiceImpl类型依赖的将不能被正确的注入，而产生错误。注意合理的设置bean的返回值类型

#### @Bean的init和destroy方法
```
public class Foo {
    public void init() {
        // initialization logic
    }
}

public class Bar {
    public void cleanup() {
        // destruction logic
    }
}

@Configuration
public class AppConfig {
    @Bean(initMethod = "init")
    public Foo foo() {
        return new Foo();
    }
     @Bean
    public Foo foo() {
        Foo foo = new Foo();
        foo.init();
        return foo;
    }


    @Bean(destroyMethod = "cleanup")
    public Bar bar() {
        return new Bar();
    }
}
```
> Init方法不是会自动调用，需要指定init方法。而destroy方法如果不加注解会自动调用close或shutdown，以为destroyMethod的默认值是inferred模式。
> 有时你可能会需要让通过JNDI方式引用的资源的生命周期不在你的Application应用里时，要取消自动调用，则设置@Bean(destroyMethod="")。具体一个例子，datasource最好都是关闭自动调用bean的destroy方法
> 
```
@Bean(destroyMethod="")
public DataSource dataSource() throws NamingException {
    return (DataSource) jndiTemplate.lookup("MyDS");
}
```
> Also, with @Bean methods, you will typically choose to use programmatic JNDI lookups: either using Spring’s JndiTemplate/JndiLocatorDelegate helpers or straight JNDI InitialContext usage, but not the JndiObjectFactoryBean variant which would force you to declare the return type as the FactoryBean type instead of the actual target type, making it harder to use for cross-reference calls in other @Bean methods that intend to refer to the provided resource here.

### @Configuration
下面的代码里，Foo这个bean在创建时通过构造方法的方式依赖了bar这个bean。这种情况下只能通过@Configuration里声明bean，而@Component方式下不行。

```
@Configuration
public class AppConfig {

    @Bean
    public Foo foo() {
        return new Foo(bar());
    }

    @Bean
    public Bar bar() {
        return new Bar();
    }
}
```
下面的方式里clientService1和clientService2都依赖了clientDao这个bean，通过@Configuration的方式就可以做到clientService1和clientService2依赖的是同一个clientDao实例。实现方式是所有的Configuration都是通过CGLIB在启动阶段创建的一个子类。在子类中，子方法在调用父方法创建bean之前，先检查容器里是否有缓存的bean。所以@Component是没有这个特性的。

```
@Configuration
public class AppConfig {

    @Bean
    public ClientService clientService1() {
        ClientServiceImpl clientService = new ClientServiceImpl();
        clientService.setClientDao(clientDao());
        return clientService;
    }

    @Bean
    public ClientService clientService2() {
        ClientServiceImpl clientService = new ClientServiceImpl();
        clientService.setClientDao(clientDao());
        return clientService;
    }

    @Bean
    public ClientDao clientDao() {
        return new ClientDaoImpl();
    }
}
```

> 因为cglib在启动时增加了一些特性，所以Configuration就会有一些使用上的限制，其中一个就是类不能是final的。4.3以后，Configuration的类允许有构造函数，包括使用@Autowired或者一个非默认的构造函数用来可以给Configuration注入依赖

#### 使用@Configuration
```
@Configuration
public class ConfigA {

    @Bean
    public A a() {
        return new A();
    }
}

@Configuration
@Import(ConfigA.class)
public class ConfigB {

    @Bean
    public B b() {
        return new B();
    }
}
```

> @Import也支持通用的Component类，与AnnotationConfigApplicationContext.register方法一样。如果配置文件少，你又想避免扫描classpath你可以用这种方式。
> 
 

#### 有依赖的Configuration

    ```
    @Configuration
    public class ServiceConfig {
        @Bean
        public TransferService transferService(AccountRepository accountRepository) {
            return new TransferServiceImpl(accountRepository);
        }
    }
    @Configuration
    public class RepositoryConfig {
        @Bean
        public AccountRepository accountRepository(DataSource dataSource) {
            return new JdbcAccountRepository(dataSource);
        }
    }
    @Configuration
    @Import({ServiceConfig.class, RepositoryConfig.class})
    public class SystemTestConfig {
    
        @Bean
        public DataSource dataSource() {
            // return new DataSource
        }
    }
    public static void main(String[] args) {
        ApplicationContext ctx = new AnnotationConfigApplicationContext(SystemTestConfig.class);
        // everything wires up across configuration classes...
        TransferService transferService = ctx.getBean(TransferService.class);
        transferService.transfer(100.00, "A123", "C456");
    }
    ```
    > 确保使用@Configuration配置是最简单方式的，因为Configuration类在初始化context时处理的特别早，这可能在依赖时会有不可预知的提前初始化问题。如果可能话，像上面那段代码一样使用参数方式注入
    > 在使用@Bean声明 BeanPostProcessor 和 BeanFactoryPostProcessor 类型定义时，通常这些@Bean方法得是static的，这样不会触发所在Configuration类实例化。否则，@Autowired和@Value将不能在Configuration类上生效，因为这个Configuration类在处理BeanPostProcessor 和 BeanFactoryPostProcessor Bean前已经实例化了。
    
#### 构造函数依赖

    ```
    @Configuration
    public class ServiceConfig {
        @Autowired
        private AccountRepository accountRepository;

        @Bean
        public TransferService transferService() {
            return new TransferServiceImpl(accountRepository);
        }
    }

    @Configuration
    public class RepositoryConfig {
        private final DataSource dataSource;
        //当Configuration类只有一个构造函数时，这个@Autowired就可以省略
        @Autowired
        public RepositoryConfig(DataSource dataSource) {
            this.dataSource = dataSource;
        }
    
        @Bean
        public AccountRepository accountRepository() {
            return new JdbcAccountRepository(dataSource);
        }
    }

    @Configuration
    @Import({ServiceConfig.class, RepositoryConfig.class})
    public class SystemTestConfig {

        @Bean
        public DataSource dataSource() {
            // return new DataSource
        }
    }

    public static void main(String[] args) {
        ApplicationContext ctx = new AnnotationConfigApplicationContext(SystemTestConfig.class);
        // everything wires up across configuration classes...
        TransferService transferService = ctx.getBean(TransferService.class);
        transferService.transfer(100.00, "A123", "C456");
    }
    ```
    上面的例子，是可以将正确的依赖注入进去，但是比如你可能不知道AccountRepository是在哪里定义的，考虑下面的方式
    
    ```
    @Configuration
    public class ServiceConfig {
    
        @Autowired
        private RepositoryConfig repositoryConfig;
    
        @Bean
        public TransferService transferService() {
            // navigate 'through' the config class to the @Bean method!
            return new TransferServiceImpl(repositoryConfig.accountRepository());
        }
    }
    ```
    上面的方式是可以明确的看出来定义的地方，但是让Service和RepositoryConfig耦合了，考虑下面的方式
    
    ```
    @Configuration
    public class ServiceConfig {
        @Autowired
        private RepositoryConfig repositoryConfig;
        @Bean
        public TransferService transferService() {
            return new TransferServiceImpl(repositoryConfig.accountRepository());
        }
    }
    @Configuration
    public interface RepositoryConfig {
        @Bean
        AccountRepository accountRepository();
    }
    
    @Configuration
    public class DefaultRepositoryConfig implements RepositoryConfig {
        @Bean
        public AccountRepository accountRepository() {
            return new JdbcAccountRepository(...);
        }
    }
    
    @Configuration
    @Import({ServiceConfig.class, DefaultRepositoryConfig.class})  // import the concrete config!
    public class SystemTestConfig {
        @Bean
        public DataSource dataSource() {
            // return DataSource
        }
    }
    
    public static void main(String[] args) {
        ApplicationContext ctx = new AnnotationConfigApplicationContext(SystemTestConfig.class);
        TransferService transferService = ctx.getBean(TransferService.class);
        transferService.transfer(100.00, "A123", "C456");
    }
    ```
    
#### 条件引入@Configuration类和@Bean
使用@Profile注解可以开启或者关闭一个Configuration类或者单独的@Bean方法。
@Profile其实是使用更灵活的@Condition来实现。下面的代码就是@Profile实现的@Condition细节

```
@Override
public boolean matches(ConditionContext context, AnnotatedTypeMetadata metadata) {
    if (context.getEnvironment() != null) {
        // Read the @Profile annotation attributes
        MultiValueMap<String, Object> attrs = metadata.getAllAnnotationAttributes(Profile.class.getName());
        if (attrs != null) {
            for (Object value : attrs.get("value")) {
                if (context.getEnvironment().acceptsProfiles(((String[]) value))) {
                    return true;
                }
            }
            return false;
        }
    }
    return true;
}
```

#### XML和Java注解混合
```
<beans>
    <!-- picks up and registers AppConfig as a bean definition -->
    <context:component-scan base-package="com.acme"/>
    <context:property-placeholder location="classpath:/com/acme/jdbc.properties"/>
    <bean class="org.springframework.jdbc.datasource.DriverManagerDataSource">
        <property name="url" value="${jdbc.url}"/>
        <property name="username" value="${jdbc.username}"/>
        <property name="password" value="${jdbc.password}"/>
    </bean>
</beans>
```

```
@Configuration
@ImportResource("classpath:/com/acme/properties-config.xml")
public class AppConfig {

    @Value("${jdbc.url}")
    private String url;

    @Value("${jdbc.username}")
    private String username;

    @Value("${jdbc.password}")
    private String password;

    @Bean
    public DataSource dataSource() {
        return new DriverManagerDataSource(url, username, password);
    }
}
```

properties-config.xml

```
<beans>
    <context:property-placeholder location="classpath:/com/acme/jdbc.properties"/>
</beans>
```

jdbc.properties

```
jdbc.url=jdbc:hsqldb:hsql://localhost/xdb
jdbc.username=sa
jdbc.password=
```

```
public static void main(String[] args) {
    ApplicationContext ctx = new AnnotationConfigApplicationContext(AppConfig.class);
    TransferService transferService = ctx.getBean(TransferService.class);
    // ...
}
```

## Environment abstraction
Profile是一组有名字的，逻辑的Bean Definitaion，当一个Profile被激活时，它下面的Bean将可用。Bean的在profile中的定义可通过xml或者Java注解的方式。
Properties源可能是来自properties文件，JVM系统属性，JNDI，Servlet Context Param，专门的Properties对象，Map等等。
Environment对象的作用就是为用户提供便捷的服务接口配置property源和解析property

### Bean definition profiles
I

