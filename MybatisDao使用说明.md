Welcome to the jcode-mybatis wiki!

MybatisDao结合Mybatis和Spring，封装了数据库的所有操作，避免每对应一个实体创建一个Dao类（有些通过继承超级Dao，但还是需要创建Dao类），使用MybatisDao后整个项目只需要一个Dao了，大大的减少了工作量，少了N多Dao类了，并且使用起来非常容易，只需copy MybatisDao到自己的项目工程里，跟平常使用方式一样，减小学习难度，或者根本就不需要学习，拿来即用。

# Mybatis配置
Mybatis跟原始使用方式的配置一样，没有任何需要改变的。
需要注意的是配置的SqlSessionTemplate，名称为sqlSession，因为MybatisDao的默认构造函数根据这个名称查找的SqlSessionTemplate，也可以通过另外一个构造方法手动指定SqlSessionTemplate，这样就可以很方便的支持多数据源的情况了，例如：

`	<!-- 数据源配置, 不使用连接池  -->`
	`<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">`
		`<property name="driverClassName" value="${jdbc.driver}" />`
		`<property name="url" value="${jdbc.url}" />`
		`<property name="username" value="${jdbc.username}"/>`
		`<property name="password" value="${jdbc.password}"/>`
	`</bean>`

	`<!--配置Mybatis -->`
	`<bean id="sqlSessionFactory" class="org.mybatis.spring.SqlSessionFactoryBean">`
		`<property name="dataSource" ref="dataSource" />`
		`<!-- 指定sqlMapConfig总配置文件，订制的environment在spring容器中不在生效 -->`
		`<!-- <property name="configLocation" value="classpath:sqlMapConfig.xml"/> -->`
		`<!--指定实体类映射文件，可以指定同时指定某一包以及子包下面的所有配置文件，mapperLocations和configLocation有一个即可，当需要为实体类指定别名时，可指定configLocation属性，再在mybatis总配置文件中采用mapper引入实体类映射文件 -->`
		`<property name="mapperLocations" value="classpath*:mapper/*.xml" />`
		`<property name="typeAliasesPackage" value="com.test.model" />`
	`</bean>`

	`<bean id="sqlSession" class="org.mybatis.spring.SqlSessionTemplate"`
		`scope="prototype">`
		`<constructor-arg index="0" ref="sqlSessionFactory" />`
	`</bean>`

# MybatisDao使用

指定命名空间创建Mybatis对象，根据实际情况创建：
MybatisDao dao = new MybatisDao(User.class.getName());

添加对象：
int result = dao.insert(user);

查询对象：
User user =  dao.select(userId);

修改对象
int result = dao.update(user);

删除对象
int result = dao.delete(user);

分页查询列表：
List<User> list = dao.selectListByPage(user, pageNum, pageSize);
或：
List<User> list = dao.selectListByPage(user, rowNum, pageSize);

查询所有：
List<User> list = dao.selectAll(user);

查询数：
int result = dao.count(user);

也可以自己指定statement，并添加任意参数，去执行类似上述的操作语句。

比如：
        /**
	 * 自定义查询单个对象
	 * 
	 * @param statement
	 * @param parameter
	 * @return
	 */
         public <T> T select(String statement, Object parameter)

其他的也类似，详细请参考具体源码API。
