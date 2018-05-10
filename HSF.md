# HSF

HSF的优雅上线，本机部署后需要[手动注册hsf服务](http://localhost:7002/hsf/online)，线上环境是自动注册的[HSF WIKI](http://gitlab.alibaba-inc.com/spring-boot/spring-boot-starter-hsf)
    
    ```
    //关闭优雅上线
    spring.hsf.delayedPublish = false
    ```
    
    
[hsf服务管理](http://hsf.alibaba.net/hsfops/serviceSearch.htm?envType=daily&filter=service&pattern=com.autonavi.dyui.pkg.ajx3.rservice.PackageService*&isConsumed=false)

