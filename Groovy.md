## Groovy

### Groovy VS Java
1. java.io.* ，java.lang.* ，java.math.BigDecimal，java.math.BigInteger，java.net.* ，java.util.* ，groovy.lang.* ，groovy.util.*
2. Static information type -> Runtime information type(Groovy)
3. Array initializers {} -> []
4. Package scope visibility i.e. @PackageScope
5. ARM (Automatic Resource Management) block 
6. Inner classes
7. Lambdas
8. GStrings '' for String， "" for GString
9. String and Character literals Char needs to cast
10. Primitives and wrappers
11. Behavour of ==
12. Conversions
13. Extra keywords: as def in trait

### Java集成Groovy
1. Eval
2. GroovyShell 可执行脚本，不能加载类
3. GroovyClassLoader 可以执行脚本和加载类
4. GroovyScriptEngine 可以支持脚本重新加载和依赖
5. CompilationUnit 可以控制编译更高级别的

### 注意点
1. The Binding instance that you pass to GroovyShell is not thread safe, and shared by all scripts.
2. A GroovyClassLoader keeps a reference of all the classes it created, so it is easy to create a memory leak.





