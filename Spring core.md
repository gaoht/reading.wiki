# Spring core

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

### 实例化bean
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
    
### Dependencies

#### 基于构造函数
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
    
#### 基于setter
1. 在调用了无参构造函数或者无参的静态factory方法之后，调用set方法
2. 建议使用构造函数指定必须的依赖，使用setter指定可选的依赖，当然也可以通过@Required注解指定该成员变量是必须的
3. Setter方式用在可选的依赖上，可以指定合理的默认值，否则，需要在有调用的地方做非空判断。Setter方式的一个好处是晚一点重新设置或者注入依赖。

#### list, set, map, 和props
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

#### p 命名空间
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
#### c 命名空间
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

#### Depends-on
可以让depends-on的bean在beanOne使用依赖前初始化，并且destory的时候先destroy依赖的bean

```
<bean id="beanOne" class="ExampleBean" depends-on="manager,accountDao">
    <property name="manager" ref="manager" />
</bean>
<bean id="manager" class="ManagerBean" />
<bean id="accountDao" class="x.y.jdbc.JdbcAccountDao" />
```
#### Lazy-init 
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

### Bean definition inheritance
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

### Annotation config
通过以下的类进行annotation的解析

* [AutowiredAnnotationBeanPostProcessor](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/beans/factory/annotation/AutowiredAnnotationBeanPostProcessor.html)
* [CommonAnnotationBeanPostProcessor](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/context/annotation/CommonAnnotationBeanPostProcessor.html)
* [PersistenceAnnotationBeanPostProcessor](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/orm/jpa/support/PersistenceAnnotationBeanPostProcessor.html)
* [RequiredAnnotationBeanPostProcessor](https://docs.spring.io/spring-framework/docs/5.0.5.RELEASE/javadoc-api/org/springframework/beans/factory/annotation/RequiredAnnotationBeanPostProcessor.html)

常用注解

#### Required 
在配置阶段依赖的property需要被populated，如果没有populated则会报出异常
#### Autowired 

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

#### Primary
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

#### Qualifier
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

##### 自定义Qualifier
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
##### 泛型Qualifier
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

    

