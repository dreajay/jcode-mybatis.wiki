Welcome to the jcode-mybatis wiki!

MybatisDao结合Mybatis和Spring，封装了数据库的所有操作，避免每对应一个实体创建一个Dao类（有些通过继承超级Dao，但还是需要创建Dao类），使用MybatisDao后整个项目只需要一个Dao了，大大的减少了工作量，少了N多Dao类了，并且使用起来非常容易，只需copy MybatisDao到自己的项目工程里，跟平常使用方式一样，减小学习难度，或者根本就不需要学习，拿来即用。

# Mybatis配置
Mybatis跟原始使用方式的配置一样，没有任何需要改变的。 

需要注意的是配置的SqlSessionTemplate，名称为sqlSession，因为MybatisDao的默认构造函数根据这个名称查找的SqlSessionTemplate，也可以通过另外一个构造方法手动指定SqlSessionTemplate，这样就可以很方便的支持多数据源的情况了，例如：

`   
<bean id="sqlSession" class="org.mybatis.spring.SqlSessionTemplate" scope="prototype">   
	<constructor-arg index="0" ref="sqlSessionFactory" />   
</bean>  
`


# MybatisDao使用

## 创建MybatisDao对象
1.指定命名空间创建MybatisDao对象： 
public MybatisDao(String mapperNamespace)     

MybatisDao dao = new MybatisDao(User.class.getName());  

2.指定命名空间mapperNamespace和SqlSessionTemplate创建MybatisDao对象：   

public MybatisDao(String mapperNamespace, SqlSessionTemplate sqlSession)

## 添加对象
int result = dao.insert(user);

## 查询对象 
User user =  dao.select(userId);

## 修改对象
int result = dao.update(user);

## 删除对象
int result = dao.delete(user);

## 分页查询列表
List<User> list = dao.selectListByPage(user, pageNum, pageSize);     

或：      

List<User> list = dao.selectListByPage(user, rowNum, pageSize);     

## 查询所有
List<User> list = dao.selectAll(user);

## 查询数
int result = dao.count(user);

## 自定义
MybatisDao支持自定义，通过指定statement，去执行数据库的增删改查操作。   

比如 自定义查询单个对象：   
  
public <T> T select(String statement, Object parameter)   

其他的也类似，详细请参考具体源码MybatisDao API： 

[https://github.com/dreajay/jcode-mybatis/blob/master/src/main/java/com/jcode/mybatis/MybatisDao.java](https://github.com/dreajay/jcode-mybatis/blob/master/src/main/java/com/jcode/mybatis/MybatisDao.java)
 