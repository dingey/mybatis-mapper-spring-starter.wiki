#  mybatis-mapper自动装配

# 引入依赖
```
<dependency>
    <groupId>com.github.dingey</groupId>
    <artifactId>mybatis-mapper-spring-starter</artifactId>
    <version>0.5.0</version>
</dependency>
```

# yml详细配置
```
mybatis:
  mapper:
    column-upper: true  #列名大写，默认false
    camel-case: true    #开启驼峰转下划线，默认true
    table-prefix: T_    #表前缀，默认空
    table-upper: true   #表名大写，默认false
    map-key: true       #是否开启两列查询映射为Map<object,object>的支持，默认false
    strategy: identity/sequence  #开启全局的主键支持，默认identity
```
identity支持mysql等自增主键的返回，只需要在主键上加上@javax.persistence.Id注解，会自动设置返回的主键。

sequence 支持oracle的序列返回，需要在主键上加上@javax.persistence.Id 及@javax.persistence.SequenceGenerator(name = "SEQ_NAME") 注解，会自动设置返回的主键。

# 关于sql关键词冲突
```
@Table(name = "'some'") //mysql 
//@Table(name = "\"some\"") //oracle
class Some {
    @Column(name = "'aaa'")
    private Long id;
}
```
# 方法一览
```
/**
     * 插入
     *
     * @param t 参数
     * @return 影响的行数
     */
    int insert(T t);

    /**
     * 可选择插入，忽略null
     *
     * @param t 参数
     * @return 影响的行数
     */
    int insertSelective(T t);

    /**
     * 更新一条记录
     *
     * @param t 参数
     * @return 影响的行数
     */
    int update(T t);

    /**
     * 更新一条记录，忽略null
     *
     * @param t 参数
     * @return 影响的行数
     */
    int updateSelective(T t);

    /**
     * 根据主键删除一条记录，如果有DeleteMark则假删除，否则真删除
     *
     * @see DeleteMark
     * @param id 主键
     * @return 影响的行数
     */
    int delete(Serializable id);

    /**
     * 根据主键查询
     *
     * @param id 主键
     * @return 一条记录
     */
    T get(Serializable id);

    /**
     * 查询列表
     *
     * @param t 参数
     * @return 列表
     */
    List<T> list(T t);

    /**
     * 查询总数
     *
     * @param t 参数
     * @return 总数
     */
    int count(T t);

    /**
     * 查询所有
     *
     * @return 列表
     */
    List<T> listAll();

    /**
     * 汇总所有
     *
     * @return 总数
     */
    int countAll();

    /**
     * 根据主键批量查询
     *
     * @param ids 主键
     * @return 列表
     */
    List<T> listByIds(@Param("ids") Iterable<Serializable> ids);
```
