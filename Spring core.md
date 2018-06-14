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
#### @Profile
```
@Configuration
@Profile("development")
public class StandaloneDataConfig {

    @Bean
    public DataSource dataSource() {
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.HSQL)
            .addScript("classpath:com/bank/config/sql/schema.sql")
            .addScript("classpath:com/bank/config/sql/test-data.sql")
            .build();
    }
}
@Configuration
@Profile("production")
public class JndiDataConfig {

    @Bean(destroyMethod="")
    public DataSource dataSource() throws Exception {
        Context ctx = new InitialContext();
        return (DataSource) ctx.lookup("java:comp/env/jdbc/datasource");
    }
}

@Configuration
public class AppConfig {

    @Bean("dataSource")
    @Profile("development")
    public DataSource standaloneDataSource() {
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.HSQL)
            .addScript("classpath:com/bank/config/sql/schema.sql")
            .addScript("classpath:com/bank/config/sql/test-data.sql")
            .build();
    }

    @Bean("dataSource")
    @Profile("production")
    public DataSource jndiDataSource() throws Exception {
        Context ctx = new InitialContext();
        return (DataSource) ctx.lookup("java:comp/env/jdbc/datasource");
    }
}

```
> 典型情况下，使用编程式JNDI查找，你可以用Spring的JndiTemplate/JndiLocatorDelegate 或者 JNDI的InitialContext，但不能使用JndiObjectFactoryBean，将使得返回值类型为一个FactoryBean Bean。

如下定义的Production注解，@Production = @Profile("production")

```
@Target(ElementType.TYPE)
@Retention(RetentionPolicy.RUNTIME)
@Profile("production")
    public @interface Production {
}
```

> 如果使用@Profile注解Configuration类，那么@Bean方法，@Import注解都只能在profile生效时有作用。如果@Configuration或者@Component使用@Profile({"p1", "p2"})，那么在使用p1或者p2的profile时激活。可以用取非比如{"p1", "!p2"}将在p1激活或者p2没有激活时使用。

当@Profile注解的@Bean在同一个类里时，不能使用同样的方法签名

```
@Configuration
public class AppConfig {

    @Bean("dataSource")
    @Profile("development")
    public DataSource standaloneDataSource() {
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.HSQL)
            .addScript("classpath:com/bank/config/sql/schema.sql")
            .addScript("classpath:com/bank/config/sql/test-data.sql")
            .build();
    }

    @Bean("dataSource")
    @Profile("production")
    public DataSource jndiDataSource() throws Exception {
        Context ctx = new InitialContext();
        return (DataSource) ctx.lookup("java:comp/env/jdbc/datasource");
    }
}
```
> 同样的@Profile不要用在重载bean的方法上，这将引起歧义，spring在创建时将按照解析构造函数的方式解析（贪婪方式，匹配最多的参数方法将生效）
#### XML bean definition profiles

```
<beans profile="development"
    xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:jdbc="http://www.springframework.org/schema/jdbc"
    xsi:schemaLocation="...">

    <jdbc:embedded-database id="dataSource">
        <jdbc:script location="classpath:com/bank/config/sql/schema.sql"/>
        <jdbc:script location="classpath:com/bank/config/sql/test-data.sql"/>
    </jdbc:embedded-database>
</beans>
```
```
<beans profile="production"
    xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:jee="http://www.springframework.org/schema/jee"
    xsi:schemaLocation="...">

    <jee:jndi-lookup id="dataSource" jndi-name="java:comp/env/jdbc/datasource"/>
</beans>
```
也可以将上面的xml合在一起

```
<beans xmlns="http://www.springframework.org/schema/beans"
    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
    xmlns:jdbc="http://www.springframework.org/schema/jdbc"
    xmlns:jee="http://www.springframework.org/schema/jee"
    xsi:schemaLocation="...">

    <!-- other bean definitions -->

    <beans profile="development">
        <jdbc:embedded-database id="dataSource">
            <jdbc:script location="classpath:com/bank/config/sql/schema.sql"/>
            <jdbc:script location="classpath:com/bank/config/sql/test-data.sql"/>
        </jdbc:embedded-database>
    </beans>

    <beans profile="production">
        <jee:jndi-lookup id="dataSource" jndi-name="java:comp/env/jdbc/datasource"/>
    </beans>
</beans>
```

#### Activating a profile
编程方式：

```
AnnotationConfigApplicationContext ctx = new AnnotationConfigApplicationContext();
ctx.getEnvironment().setActiveProfiles("development");
ctx.register(SomeConfig.class, StandaloneDataConfig.class, JndiDataConfig.class);
ctx.refresh();
```
Properties方式spring.profiles.active，可以通过系统环境变量，JVM属性，Servlet参数，甚至JNDI。在集成测试时，spring-test模块的@ActiveProfiles可以设置激活指定profile。

多个profile激活的方式：

```
ctx.getEnvironment().setActiveProfiles("profile1", "profile2");
```
```
-Dspring.profiles.active="profile1,profile2"
```

#### 默认Profile
```
@Configuration
@Profile("default")
public class DefaultDataConfig {

    @Bean
    public DataSource dataSource() {
        return new EmbeddedDatabaseBuilder()
            .setType(EmbeddedDatabaseType.HSQL)
            .addScript("classpath:com/bank/config/sql/schema.sql")
            .build();
    }
}
```

如果没有profile激活，则默认将使用default指定的profile。可以通过Environment的setDefaultProfiles()或者指定spring.profiles.default修改默认的profile。

### PropertySource
```
ApplicationContext ctx = new GenericApplicationContext();
Environment env = ctx.getEnvironment();
boolean containsFoo = env.containsProperty("foo");
System.out.println("Does my environment contain the 'foo' property? " + containsFoo);
```
一个PropertySource由任何key-value源，和StandardEnvironment构成。StandardEnvironment由
JVM参数和系统环境变量参数构成。
> 默认的property sources是StandardEnvironment，StandardServletEnvironment包含了Servlet配置和Servlet Context参数。另外还可以开启JndiPropertySource。

Property的查找是按优先级查找的，StandardServletEnvironment的查找优先级如下(越上面的优先级越高)：
1. ServletConfig参数 （DispatcherServlet Context）
2. ServletContext参数 （web.xml context-params）
3. JNDI环境变量 （java:comp/env/）
4. JVM属性 （"-D" 命令行指定的）
5. JVM系统环境变量 （操作系统环境变量）

可以加入自己的property配置

```
ConfigurableApplicationContext ctx = new GenericApplicationContext();
MutablePropertySources sources = ctx.getEnvironment().getPropertySources();
sources.addFirst(new MyPropertySource());
```
上面的例子里，MyPropertySource被作为最高优先级的property source查找。

### @PropertySource
```
@Configuration
@PropertySource("classpath:/com/myco/app.properties")
public class AppConfig {

    @Autowired
    Environment env;

    @Bean
    public TestBean testBean() {
        TestBean testBean = new TestBean();
        testBean.setName(env.getProperty("testbean.name"));
        return testBean;
    }
}
```

可以使用${…​}占位符在@PropertySource的路径上，这些占位符将使用已解析的环境参数替代。

```
@Configuration
@PropertySource("classpath:/com/${my.placeholder:default/path}/app.properties")
public class AppConfig {

    @Autowired
    Environment env;

    @Bean
    public TestBean testBean() {
        TestBean testBean = new TestBean();
        testBean.setName(env.getProperty("testbean.name"));
        return testBean;
    }
}
```

> 根据Java 8的约定，@PropertySource是可以多次使用的。注意，多个@PropertySource需要在同一级别上使用：要么在Configuration类上，要么在相同的自定义注解里的元注解（meta-annotations）。不推荐混合使用直接注解或者元注解，因为直接注解将覆盖元注解。

### 占位符解析
主要在容器里存在customer，不管是来自系统环境变量，JVM属性还是其他都可以解析出来

```
<beans>
    <import resource="com/bank/service/${customer}-config.xml"/>
</beans>
```
 
## 注册一个LoadTimeWeaver
```java
@Configuration
@EnableLoadTimeWeaving
public class AppConfig {
}
```

```
<beans>
    <context:load-time-weaver/>
</beans>
```

一旦在ApplicationContext里配置了，任何实现了LoadTimeWeaverAware接口的Bean都会有个指向load-time weaver实例的引用。对于加载时间(load-time)比较需要的JPA类转换里，与[Spring’s JPA support](https://docs.spring.io/spring/docs/5.0.5.RELEASE/spring-framework-reference/data-access.html#orm-jpa)配合使用时发挥作用。

## ApplicationContext更多
org.springframework.beans.factory这个包提供了基本的管理和维护bean功能，包括通过编程的方式。 org.springframework.context增加了ApplicationContext接口，其扩展了BeanFactory接口，同时也提供了更多面向应用框架的功能。

### MessageSource国际化
ApplicationContext实现了MessageSource接口。
Spring提供了2个MessageSource接口，ResourceBundleMessageSource和StaticMessageSource。两个实现类都实现了HierarchicalMessageSource为了继承层级。
ResourceBundleMessageSource使用

```xml
<beans>
    <bean id="messageSource"
            class="org.springframework.context.support.ResourceBundleMessageSource">
        <property name="basenames">
            <list>
                <value>format</value>
                <value>exceptions</value>
                <value>windows</value>
            </list>
        </property>
    </bean>
</beans>
```
上面的例子，需要3个资源bundle，分别是format，exceptions和windows。

```
# in format.properties
message=Alligators rock!
```
```
# in exceptions.properties
argument.required=The {0} argument is required.
```
使用举例

```java
public static void main(String[] args) {
    MessageSource resources = new ClassPathXmlApplicationContext("beans.xml");
    String message = resources.getMessage("message", null, "Default", null);
    System.out.println(message);
}

public class Example {
    @Autowired
    private MessageSource messages;
    public void setMessages(MessageSource messages) {
        this.messages = messages;
    }
    public void execute() {
        String message = this.messages.getMessage("argument.required",
            new Object [] {"userDao"}, "Required", null);
        System.out.println(message);
    }
}
```
关于国际化，Spring的MessageSource实现了与JDK同样的本地化解析逻辑。就是说，如果要使用英国英语(en-GB)，你可以添加3个英语本地化的文件format_en_GB.properties，exceptions_en_GB.properties和windows_en_GB.properties。

```
# in exceptions_en_GB.properties
argument.required=Ebagum lad, the {0} argument is required, I say, required.
```

```java
public static void main(final String[] args) {
    MessageSource resources = new ClassPathXmlApplicationContext("beans.xml");
    String message = resources.getMessage("argument.required",
        new Object [] {"userDao"}, "Required", Locale.UK);
    System.out.println(message);
}
```

> 提供了相比实现了标准JDK的ResourceBundleMessageSource更灵活的ReloadableResourceBundleMessageSource。ReloadableResourceBundleMessageSource可以从任何Spring资源路径读取bundle资源，并且可以支持bundle文件的热加载。

### 标准和自定义事件
在ApplicationContext中的事件处理是通过ApplicationEvent类和ApplicationListener接口来做的。如果一个bean实现了ApplicationListener接口，每次一个ApplicationEvent触发发布到ApplicationContext，这个实现类bean将被通知到。事实上，这个就是标准的观察者模式。
SPring提供了下面的事件

|Event|Explanation|
|---|---|
|ContextRefreshedEvent|Published when the ApplicationContext is initialized or refreshed, for example, using the refresh() method on the ConfigurableApplicationContext interface. "Initialized" here means that all beans are loaded, post-processor beans are detected and activated, singletons are pre-instantiated, and the ApplicationContext object is ready for use. As long as the context has not been closed, a refresh can be triggered multiple times, provided that the chosen ApplicationContext actually supports such "hot" refreshes. For example, XmlWebApplicationContext supports hot refreshes, but GenericApplicationContext does not.|
|ContextStartedEvent|Published when the ApplicationContext is started, using the start() method on the ConfigurableApplicationContext interface. "Started" here means that all Lifecycle beans receive an explicit start signal. Typically this signal is used to restart beans after an explicit stop, but it may also be used to start components that have not been configured for autostart , for example, components that have not already started on initialization.|
|ContextStoppedEvent|Published when the ApplicationContext is stopped, using the stop() method on the ConfigurableApplicationContext interface. "Stopped" here means that all Lifecycle beans receive an explicit stop signal. A stopped context may be restarted through a start() call.|
|ContextClosedEvent|Published when the ApplicationContext is closed, using the close() method on the ConfigurableApplicationContext interface. "Closed" here means that all singleton beans are destroyed. A closed context reaches its end of life; it cannot be refreshed or restarted.|
|RequestHandledEvent|A web-specific event telling all beans that an HTTP request has been serviced. This event is published after the request is complete. This event is only applicable to web applications using Spring’s DispatcherServlet.|

定义一个Event

```java
public class BlackListEvent extends ApplicationEvent {
    private final String address;
    private final String test;
    public BlackListEvent(Object source, String address, String test) {
        super(source);
        this.address = address;
        this.test = test;
    }
    // accessor and other methods...
}
```
触发Event

```java
public class EmailService implements ApplicationEventPublisherAware {

    private List<String> blackList;
    private ApplicationEventPublisher publisher;

    public void setBlackList(List<String> blackList) {
        this.blackList = blackList;
    }

    public void setApplicationEventPublisher(ApplicationEventPublisher publisher){
        this.publisher = publisher;
    }

    public void sendEmail(String address, String text) {
        if (blackList.contains(address)) {
            BlackListEvent event = new BlackListEvent(this, address, text);
            publisher.publishEvent(event);
            return;
        }
        // send email...
    }
}
```
监听Event

```java
public class BlackListNotifier implements ApplicationListener<BlackListEvent> {
    private String notificationAddress;
    public void setNotificationAddress(String notificationAddress) {
        this.notificationAddress = notificationAddress;
    }
    public void onApplicationEvent(BlackListEvent event) {
        // notify appropriate parties via notificationAddress...
    }
}
```

配置文件

```xml
<bean id="emailService" class="example.EmailService">
    <property name="blackList">
        <list>
            <value>known.spammer@example.org</value>
            <value>known.hacker@example.org</value>
            <value>john.doe@example.org</value>
        </list>
    </property>
</bean>

<bean id="blackListNotifier" class="example.BlackListNotifier">
    <property name="notificationAddress" value="blacklist@example.org"/>
</bean>
```
#### 注解方式的事件监听
```java
public class BlackListNotifier {
    private String notificationAddress;
    public void setNotificationAddress(String notificationAddress) {
        this.notificationAddress = notificationAddress;
    }
    @EventListener
    public void processBlackListEvent(BlackListEvent event) {
        // notify appropriate parties via notificationAddress...
    }
}
```

多事件，无参数

```java
@EventListener({ContextStartedEvent.class, ContextRefreshedEvent.class})
public void handleContextStart() {
    //...
}
```

通过SpEL表达式过滤事件

```java
@EventListener(condition = "#blEvent.test == 'foo'")
public void processBlackListEvent(BlackListEvent blEvent) {
    // notify appropriate parties via notificationAddress...
}
```
事件SpEL表达式

|Name|Location|Description|Example|
|---|---|---|---|
|Event|root object|The actual ApplicationEvent|#root.event|
|Arguments array|root object|The arguments (as array) used for invoking the target|#root.args[0]|
|Argument name|evaluation context|Name of any of the method arguments. If for some reason the names are not available (e.g. no debug information), the argument names are also available under the #a<#arg> where #arg stands for the argument index (starting from 0).|#blEvent or #a0 (one can also use #p0 or #p<#arg> notation as an alias).|

如果要在处理完事件后发起另一个事件，只要修改返回值类型从void改为事件类型。如果你要触发多个事件，返回一个事件Collection即可。下面的方式异步监听不支持

```java
@EventListener
public ListUpdateEvent handleBlackListEvent(BlackListEvent event) {
    // notify appropriate parties via notificationAddress and
    // then publish a ListUpdateEvent...
}
```

创建一个异步监听

```java
@EventListener
@Async
public void processBlackListEvent(BlackListEvent event) {
    // BlackListEvent is processed in a separate thread
}
```
使用异步事件需要注意：

1. 如果处理事件过程中抛Exception了，将没法被caller捕获到。具体可查看AsyncUncaughtExceptionHandler。
2. 异步监听不能发送新事件。如果要发布新事件，注入ApplicationEventPublisher

如果你要监听先后顺序有要求，可以使用@Order

```java
@EventListener
@Order(42)
public void processBlackListEvent(BlackListEvent event) {
    // notify appropriate parties via notificationAddress...
}
```
使用泛型。下面的监听只能监听例如class PersonCreatedEvent extends EntityCreatedEvent<Person> { …​ }，有泛型定义的事件。

```java
@EventListener
public void onPersonCreated(EntityCreatedEvent<Person> event) {
    ...
}
```
在一些情况下按照同样的泛型方式定义比较负责，可以实现ResolvableTypeProvider接口

```java
public class EntityCreatedEvent<T>
        extends ApplicationEvent implements ResolvableTypeProvider {
    public EntityCreatedEvent(T entity) {
        super(entity);
    }
    @Override
    public ResolvableType getResolvableType() {
        return ResolvableType.forClassWithGenerics(getClass(),
                ResolvableType.forInstance(getSource()));
    }
}
```

### 访问底层资源
Application是一个ResourceLoader，可以加载Resource。Resource可以说是JDK的java.net.URL加了更多特性的实现，事实上，Resource包装了一个java.net.URL的对象。Resource可以从classpath，文件系统，任何可以用URL描述的资源以及其他资源。

## BeanFactory
BeanFactory VS ApplicationContext

|Feature|BeanFactory|ApplicationContext|
|---|---|---|		
|Bean instantiation/wiring|Yes|Yes|
|Automatic BeanPostProcessor registration|No|Yes|
|Automatic BeanFactoryPostProcessor registration|No|Yes|
|Convenient MessageSource access (for i18n)|No|Yes|
|ApplicationEvent publication|No|Yes|
    
# Resources
## Resource
```
public interface Resource extends InputStreamSource {

    boolean exists();

    boolean isOpen();

    URL getURL() throws IOException;

    File getFile() throws IOException;

    Resource createRelative(String relativePath) throws IOException;

    String getFilename();

    String getDescription();

}
```
```
public interface InputStreamSource {

    InputStream getInputStream() throws IOException;

}
```
## Resource实现
1. UrlResource
    File，HTTP target，FTP target
2. ClassPathResource
    从Class path使用thread context class loader, a given class loader, or a given class加载资源
3. FileSystemResource
4. ServletContextResource
    从相关web应用的根目录加载资源    
## ResourceLoader
```
public interface ResourceLoader {
    Resource getResource(String location);
}
```

### Resource 字符串
|Prefix|Example|Explanation|
|---|---|---|
|classpath:|classpath:com/myapp/config.xml|Loaded from the classpath|
|file:|file:///data/config.xml|Loaded as a URL, from the filesystem.|
|http:|http://myserver/logo.png|Loaded as a URL.|
|(none)|/data/config.xml|Depends on the underlying ApplicationContext.|

## ResourceLoaderAware
```
public interface ResourceLoaderAware {
    void setResourceLoader(ResourceLoader resourceLoader);
}
```
注入ResourceLoader可以用ResourceLoaderAware。或者使用依赖注入，@Autowired注解。ApplicationContext实现了ResourceLoaderAware。

## Resource作为依赖
需要在一个Bean里加载Resource，比如：

```
<bean id="myBean" class="...">
    <property name="template" value="some/resource/path/myTemplate.txt"/>
    <property name="template1" value="file:///some/resource/path/myTemplate.txt"/>
    <property name="template2" value="classpath:some/resource/path/myTemplate.txt">
</bean>
```
可以在myBean里注入ResourceLoader来加载property template指定的资源，这个在动态加载资源时很有用，比如根据用户角色加载不同的资源。

## Resource Path
### Wildcards
Spring使用PathMatcher组件来匹配wildcard。
Ant-style风格的匹配符

```
/WEB-INF/*-context.xml
com/mycompany/**/applicationContext.xml
file:C:/some/path/*-context.xml
classpath:com/mycompany/**/applicationContext.xml
```
    
#### Classpath*: 
```
ApplicationContext ctx =
    new ClassPathXmlApplicationContext("classpath*:conf/appContext.xml");
```
上面的配置将加载classpath下所有符合conf/appContext.xml的资源。
> classpath*:是依赖ClassLoader.getResources的，所以不同的ClassLoader实现可能会有不同的加载结果。可以在使用前```getClass().getClassLoader().getResources("<someFileInsideTheJar>")```测试一下

classpath*:可以和PathMatcher匹配一同使用，```classpath*:META-INF/*-beans.xml```，通过ClassLoader.getResources()获取没有匹配符部分的资源，然后通过PathMatcher匹配子资源

```
classpath:com/mycompany/**/service-context.xml
```
当使用上面的匹配方式时，因为classpath方式是通过ClassLoader来加载的，如果在多个classloader下有多个com/mycompany，将使用第一个匹配的classloader位置加载，有可能取不到相应的资源。可以使用classpath*:保证是从所有classpath下加载资源。

### FileSystemResource注意
```
ApplicationContext ctx =
    new FileSystemXmlApplicationContext("conf/context.xml");
```
```
ApplicationContext ctx =
    new FileSystemXmlApplicationContext("/conf/context.xml");
```
这两个是一样的，即使第二个加了/也不是按照绝对地址来加载资源，而按照相对于当前的工作目录。

```
// actual context type doesn't matter, the Resource will always be UrlResource
ctx.getResource("file:///some/resource/path/myTemplate.txt");
```
```
// force this FileSystemXmlApplicationContext to load its definition via a UrlResource
ApplicationContext ctx =
    new FileSystemXmlApplicationContext("file:///conf/context.xml");
```

## 验证，数据绑定和类型转换
```
public class Person {

    private String name;
    private int age;

    // the usual getters and setters...
}
public class PersonValidator implements Validator {

    /**
     * This Validator validates *just* Person instances
     */
    public boolean supports(Class clazz) {
        return Person.class.equals(clazz);
    }

    public void validate(Object obj, Errors e) {
        ValidationUtils.rejectIfEmpty(e, "name", "name.empty");
        Person p = (Person) obj;
        if (p.getAge() < 0) {
            e.rejectValue("age", "negativevalue");
        } else if (p.getAge() > 110) {
            e.rejectValue("age", "too.darn.old");
        }
    }
}
```
复杂的对象验证

```
public class CustomerValidator implements Validator {

    private final Validator addressValidator;

    public CustomerValidator(Validator addressValidator) {
        if (addressValidator == null) {
            throw new IllegalArgumentException("The supplied [Validator] is " +
                "required and must not be null.");
        }
        if (!addressValidator.supports(Address.class)) {
            throw new IllegalArgumentException("The supplied [Validator] must " +
                "support the validation of [Address] instances.");
        }
        this.addressValidator = addressValidator;
    }

    /**
     * This Validator validates Customer instances, and any subclasses of Customer too
     */
    public boolean supports(Class clazz) {
        return Customer.class.isAssignableFrom(clazz);
    }

    public void validate(Object target, Errors errors) {
        ValidationUtils.rejectIfEmptyOrWhitespace(errors, "firstName", "field.required");
        ValidationUtils.rejectIfEmptyOrWhitespace(errors, "surname", "field.required");
        Customer customer = (Customer) target;
        try {
            errors.pushNestedPath("address");
            ValidationUtils.invokeValidator(this.addressValidator, customer.getAddress(), errors);
        } finally {
            errors.popNestedPath();
        }
    }
}
```
# Spring AOP
Spring AOP使用JDK动态代理来实现AOP代理，当目标对象没有实现接口时，使用CGLIB来实现代理。

## @AspectJ 支持
### 开启@AspectJ支持
```java
@Configuration
@EnableAspectJAutoProxy
public class AppConfig {

}
```
```xml
<aop:aspectj-autoproxy/>
```
### 声明aspect
```xml
<bean id="myAspect" class="org.xyz.NotVeryUsefulAspect">
    <!-- configure properties of aspect here as normal -->
</bean>
```

```java
package org.xyz;
import org.aspectj.lang.annotation.Aspect;
@Aspect
public class NotVeryUsefulAspect {

}
```
或者使用自动扫描特性

```java
package org.xyz;
import org.aspectj.lang.annotation.Aspect;
@Aspect
@Component
public class NotVeryUsefulAspect {

}
```
> Spring AOP中不能让aspect自身作为advice的目标

### 声明pointcut
Spring AOP只支持执行方法上的join points，也就是说，只支持Spring bean的方法作为join point。Pointcut包含2部分，方法签名包括名字和任意参数，和一个决定我们关心哪个执行方法的pointcut表达式。
```java
@Pointcut("execution(* transfer(..))")// the pointcut expression
private void anyOldTransfer() {}// the pointcut signature
```
[AspectJ Programming Guide](https://www.eclipse.org/aspectj/doc/released/progguide/index.html) 

[the AspectJ 5 Developers Notebook](https://www.eclipse.org/aspectj/doc/released/adk15notebook/index.html)

> Spring不支持的pointcut标识符call, get, set, preinitialization, staticinitialization, initialization, handler, adviceexecution, withincode, cflow, cflowbelow, if, @this, and @withincode

* execution 匹配方法join point
* within 限制匹配的join point在指定的类型里
* this limits matching to join points (the execution of methods when using Spring AOP) where the bean reference (Spring AOP proxy) is an instance of the given type
* target 限制匹配的join point是指定的实例类型
* args 限制匹配的join point参数是指定的参数类型
* @target 限制匹配的join point是有指定的注解类型
* @args 限制匹配的join point在运行期传递的实参类型有指定的注解类型
* @whithin 限制匹配的join point类型包含了指定的注解类型
* @annotation 限制匹配的join point方法有指定的注解


