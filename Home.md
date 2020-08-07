#  mybatis-mapper自动装配

# 引入依赖
```
<dependency>
    <groupId>com.github.dingey</groupId>
    <artifactId>mybatis-mapper-spring-starter</artifactId>
    <version>0.3.1</version>
</dependency>
```
# yml配置一览
```
mybatis:
  mapper:
    column-upper: true  #列名大写
    camel-case: true    #开启驼峰转下划线
    table-prefix: T_    #表前缀
    table-upper: true   #表名大写
    map-key: true       #是否开启两列查询映射为Map<object,object>的支持
    strategy: identity/sequence  #开启全局的主键支持
```
identity支持mysql等自增主键的返回，只需要在主键上加上@javax.persistence.Id注解，会自动设置返回的主键。
sequence 支持oracle的序列返回，需要在主键上加上@javax.persistence.Id 及@javax.persistence.SequenceGenerator(name = "SEQ_NAME") 注解，会自动设置返回的主键。