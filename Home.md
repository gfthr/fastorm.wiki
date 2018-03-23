# 使用教程

### [ORM-FastOrm基础](https://github.com/gfthr/fastorm/wiki/ORM-FastOrm%E5%9F%BA%E7%A1%80)

etmvc中访问数据可以使用JDBC,HIBERNATE等，鉴于JDBC的烦琐和HIBERNATE的复杂，我们同时提供了一个ORM的简易实现版本FastOrm。在大多数中小型WEB系统中，使用FastOrm就足够了。

1、使用前须将et-ar.jar, asm.jar, cglib.jar等包引入项目，然后进行配置FastOrm.properties：

```java
domain_base_class=com.et.ar.FastOrmBase

com.et.ar.FastOrmBase.driver_class=com.mysql.jdbc.Driver
com.et.ar.FastOrmBase.url=jdbc:mysql://localhost/mydb
com.et.ar.FastOrmBase.username=root
com.et.ar.FastOrmBase.password=soft123456
com.et.ar.FastOrmBase.pool_size=2
```
在上面配置中我们配置了MYSQL数据库连接，配置文件FastOrm.properties放在CLASSPATH能找到的地方就好。
2、我们来建立一张数据表：
```sql
create table users(
    id int primary key auto_increment,
    name varchar(10) default null,
    addr varchar(50) default null,
    email varchar(50) default null,
    remark varchar(50) default null
)
```

然后建立对应的域对象：

```sql
@Table(name="users")
public class User extends FastOrmBase{
    @Id private Integer id;
    @Column private String name;
    @Column private String addr;
    @Column private String email;
    @Column private String remark;
    //get,set...
}
```
我们的域模型对象继承自FastOrmBase，到些，ORM就建立完成了，我们看到，不需要复杂的配置文件，仅用几个简单的注解就完成了。

3、基本的CRUD操作

增加记录：
```java
User user = new User();
user.setName("name1");
user.setAddr("addr1");
user.setEmail("name1@gmail.com");
user.save();
```
修改记录：
```java
User user = User.find(User.class, 3);
user.setRemark("user remark");
user.save();
```

删除记录：

```java
User user = User.find(User.class, 3);
user.destroy();
```

查询记录：
```java
List<User> users = User.findAll(User.class);
for(User user: users){
    System.out.println(user.getName());
}
```

条件查询：
```java
List<User> users = User.findAll(User.class, "addr like ?", new Object[]{"%百花路%"});
for(User user: users){
    System.out.println(user.getName());
}
```
我们看到，借助FastOrm，操作数据是如此容易。

### [利用etmvc编写用户管理小例子](https://github.com/gfthr/fastorm/wiki/%E5%88%A9%E7%94%A8etmvc%E7%BC%96%E5%86%99%E7%94%A8%E6%88%B7%E7%AE%A1%E7%90%86%E5%B0%8F%E4%BE%8B%E5%AD%90)

我们来编写一个用户资料管理的小程序，旨在说明etmvc的基本用法。需具备的基础：

  * 理解基本控制器
  * FastOrm操作基础
现在建立一个测试用的表结构：

```sql
create table users(
id int primary key auto_increment,
name varchar(10) default null,
addr varchar(50) default null,
email varchar(50) default null,
remark varchar(50) default null
)
```
接下来建立对应的模型对象：
```java
@Table(name="users")
public class User extends FastOrmBase{
    @Id private Integer id;
    @Column
    @NotEmpty(message="用户名称必须填写")
    private String name;
    @Column private String addr;
    @Column
    @Email(message="邮箱格式不对")
    private String email;
    @Column private String remark;
    //get,set...
}
```

注意到我们对name, email进行了有效性约束。

现在，我们来编写控制器代码，包括了用户管理的CRUD操作：

```java
public class UserController extends ApplicationController{
    /**
     * 显示用户列表页面
     */
    public void index() throws Exception{
        List<User> users = User.findAll(User.class);
        request.setAttribute("users", users);
    }

    /**
     * 新建用户页面
     */
    public void create(){
    }

    /**
     * 保存新增用户
     */
    public JspView save(User user) throws Exception{
        if (user.save()){
            redirect("index");  //重定向到列表页面
            return null;
        }
        else{
            return new JspView("create.jsp", "user", user);
        }
    }
    
    /**
     * 修改指定的用户资料页面
     */
    public void edit(int id) throws Exception{
        User user = User.find(User.class, id);
        request.setAttribute("user", user);
    }
    
    /**
     * 更新指定的用户资料
     */
    public JspView update(int id) throws Exception{
        User user = User.find(User.class, id);
        user = User.updateModel(user, request.getParameterMap());
        if (user.save()){
            redirect("index");  //重定向到列表页面
            return null;
        }
        else{
            return new JspView("edit.jsp", "user", user);
        }
    }
    
    public void destroy(int id) throws Exception{
        User user = User.find(User.class, id);
        user.destroy();
        redirect("index");  //重定向到列表页面
    }
}
```

最后，是JSP视图，先来看用户列表的视图index.jsp：

```jsp
<h1>用户列表</h1>
<table border="1">
    <tr>
        <th>名称</th>
        <th>地址</th>
        <th>邮箱</th>
        <th>备注</th>
        <th style="width:80px;">操作</th>
    </tr>
    <c:forEach items="${users}" var="user">
        <tr>
            <td>${user.name}</td>
            <td>${user.addr}</td>
            <td>${user.email}</td>
            <td>${user.remark}</td>
            <td>
                <a href="<c:url value="/user/edit/${user.id}"/>">修改</a>
                <a href="<c:url value="/user/destroy/${user.id}"/>">删除</a>
            </td>
        </tr>
    </c:forEach>
</table>
<a href="<c:url value="/user/create"/>">增加</a>
```

新建用户资料页面create.jsp：

```jsp
<h1>新增用户资料</h1>
<form action="<c:url value="/user/save"/>" method="POST">
    <jsp:include page="form.jsp"/>
    <input type="submit" value="提交">
    <input type="reset" value="重置">
</form>
```

修改用户资料页面edit.jsp：

```jsp
<h1>修改用户资料</h1>
<form action="<c:url value="/user/update/${user.id}"/>" method="POST">
    <jsp:include page="form.jsp"/>
    <input type="submit" value="提交">
    <input type="reset" value="重置">
</form>
```

新增和修改页面共用了一个表单form.jsp：

```jsp
<div>
    <c:if test="${fn:length(user.errors)>0}">
        <ul>
            <c:forEach items="${user.errors}" var="err">
                <li style="color:red;">${err}</li>
            </c:forEach>
        </ul>
    </c:if>
</div>
<table>
    <tr>
        <th>名称</th>
        <td><input type="text" name="name" value="${user.name}"></td>
    </tr>
    <tr>
        <th>地址</th>
        <td><input type="text" name="addr" value="${user.addr}"></td>
    </tr>
    <tr>
        <th>邮箱</th>
        <td><input type="text" name="email" value="${user.email}"></td>
    </tr>
    <tr>
        <th>备注</th>
        <td><input type="text" name="remark" value="${user.remark}"></td>
    </tr>
</table>
```

至此，程序编写完毕。

### [FastOrm中同时访问多个数据库](https://github.com/gfthr/fastorm/wiki/FastOrm%E4%B8%AD%E5%90%8C%E6%97%B6%E8%AE%BF%E9%97%AE%E5%A4%9A%E4%B8%AA%E6%95%B0%E6%8D%AE%E5%BA%93)

我们先来看一下FastOrm（下简称AR）的基本配置：

```java
domain_base_class=com.et.ar.FastOrmBase

com.et.ar.FastOrmBase.driver_class=com.mysql.jdbc.Driver
com.et.ar.FastOrmBase.url=jdbc:mysql://localhost/mydb
com.et.ar.FastOrmBase.username=root
com.et.ar.FastOrmBase.password=soft123456
com.et.ar.FastOrmBase.pool_size=2
```

其中的配置项domain\_base\_class是我们域模型对象的基类，我们在定义模型类时必须让其继承FastOrmBase，AR将根据此找到对应的数据库连接。

如果我们想同时使用多个数据库，这时我们可以先定义二个基类：

```java
public class Base1 extends FastOrmBase{
}
public class Base2 extends FastOrmBase{
}
```

然后进行配置：

```java
domain_base_class=models.Base1 models.Base2

models.Base1.driver_class=com.mysql.jdbc.Driver
models.Base1.url=jdbc:mysql://localhost/mydb1
models.Base1.username=root
models.Base1.password=soft123456
models.Base1.pool_size=2

models.Base2.driver_class=com.mysql.jdbc.Driver
models.Base2.url=jdbc:mysql://localhost/mydb2
models.Base2.username=root
models.Base2.password=soft123456
models.Base2.pool_size=2
```

我们只要让我们的模型类继承Base1或Base2，就能正确使用对应的数据库连接。如果那一天又要改回去连接一个数据库了，只要改一下这个FastOrm.properties属性文件就OK了。

AR中同时访问多个数据库时是不是很简单。

### [FastOrm中的关联](https://github.com/gfthr/fastorm/wiki/FastOrm%E4%B8%AD%E7%9A%84%E5%85%B3%E8%81%94)

我们在FastOrm（下简称AR）中提供一对一、一对多、多对一等关联，分述如下：

1、一对多：一对多关联是指一个类（比如Author）拥有另一个类（比如Book）的多个实例，用@HashMany注解描述：

```java
@Table(name="authors")
public class Author extends FastOrmBase{
    @Id private Integer id;
    @Column private String name;

    @HasMany(foreignKey="authorId", dependent=DependentType.DELETE, order="id")
    private List<Book> books;
    //get,set...
}
```

```java
@Table(name="books")
public class Book extends FastOrmBase{
    @Id private Integer id;
    @Column private Integer authorId;
    @Column private String name;

    @BelongsTo(foreignKey="authorId")
    private Author author;
    //get,set...
}
```

@HasMany有几个属性：

foreignKey指定多方的外键，必须指定。
dependent指定在删除主表时做何操作，可选。有DELETE，DESTROY，NULLIFY，DELETE是简单的删除从表记录；DESTROY是再以级联的方式销毁从表对应的对象，如果这种级联关系有二级以上，则使用DESTROY会比较合适；NULLIFY是将从表的外键置为NULL值而并不删除。
order指定获取从表对应的记录时的排序字段，可选。

2、一对一：一对一是一对多的特例，使用@HasOne描述，如：
```java
@Table(name="authors")
public class Author extends FastOrmBase{
    @Id private Integer id;
    @Column private String name;
    
    @HasOne(foreignKey="authorId")
    private Book book;
    //get,set...
}
```

@HasOne注解的其他用法同@HasMany。

3、多对一：是指一个类属于另一个类，比如上面的Book类，使用@BelongsTo注解描述多对一关系。

好了，定义了模型对象之间的关联之后，我们的编码简单了很多，比如我们要访问某个作者所拥有的图书，可以这样写：
```java
Author author = Author.find(Author.class, 1);
List<Book> books = author.getBooks();
for(Book book: books){
    System.out.println(book.getName());
}
```

AR会维护对象之间的关联，在级联保存、删除及更新操作中都能保证在一个事务中，要么全部成功，要么全部失败。

比如我们想删除某个作者及其拥有的图书记录，可以这样写：

```java
Author author = Author.find(Author.class, 1);
author.destroy();
```
建立一个新的Author对象及其对应的Book对象集合，并同时保存进数据库，可以这样写：

```java
Author author = new Author();
author.setName("author1");
List<Book> books = new ArrayList<Book>();
for(int i=0; i<3; i++){
    Book book = new Book();
    book.setName("book" + i);
    books.add(book);
}
author.setBooks(books);
author.save();
```

我们看到，AR帮我们做了大部分工作，她会记住对象之间的关联并试图维护这种关系。

当然，实际情况很复杂，但AR能够完成大多数的工作。


### [FastOrm中集成spring](https://github.com/gfthr/fastorm/wiki/FastOrm%E4%B8%AD%E9%9B%86%E6%88%90spring)

etmvc中FastOrm（下称AR）在使用上可以独立使用，其数据库的连接信息通过FastOrm.properties进行配置。
AR提供一个简单的连接池实现，如果需要使用更高效的连接池，则可以利用spring来进行配置。AR集成spring分二步进行：

1、配置spring的连接池

```xml
<bean id="dataSource" class="org.springframework.jdbc.datasource.DriverManagerDataSource">
    <property name="driverClassName" value="com.mysql.jdbc.Driver"/>
    <property name="url" value="jdbc:mysql://localhost/mydb"/>
    <property name="username" value="root"/>
    <property name="password" value="soft123456"/>
</bean>
```

2、配置AR的连接工厂
```xml
<bean id="ds1" class="com.et.ar.ConnectionFactoryBean">
    <property name="domainBaseClass" value="com.et.ar.FastOrmBase"/>
    <property name="adapterClass" value="com.et.ar.adapters.MySqlAdapter"/>
    <property name="dataSource" ref="dataSource"/>
</bean>
```

这样就完成了切换数据源的操作，下面再给出一个使用多数据库的配置实例

```xml
<bean id="dataSource1"
   class="org.springframework.jdbc.datasource.DriverManagerDataSource"
   p:driverClassName="com.microsoft.sqlserver.jdbc.SQLServerDriver"
   p:url="jdbc:sqlserver://192.168.10.21:1433;databaseName=smqxt;user=data1;password=data1qaz"
   p:username="data1"
   p:password="data1qaz" />
<bean id="dataSource2"
   class="org.springframework.jdbc.datasource.DriverManagerDataSource"
   p:driverClassName="com.mysql.jdbc.Driver"
   p:url="jdbc:mysql://localhost/mydb"
   p:username="root"
   p:password="soft123456" />
   
<bean id="connection1" 
   class="com.et.ar.ConnectionFactoryBean"
   p:domainBaseClass="com.et.ar.FastOrmBase"
   p:dataSource-ref="dataSource1" />
<bean id="connection2" 
   class="com.et.ar.ConnectionFactoryBean"
   p:domainBaseClass="javaapplication1.User"
   p:dataSource-ref="dataSource2" />
```

### [FastOrm中使用事务](https://github.com/gfthr/fastorm/wiki/FastOrm%E4%B8%AD%E4%BD%BF%E7%94%A8%E4%BA%8B%E5%8A%A1)

FastOrm中模型对象调用的每个方法如save, destroy, create, update等都是原子的，都受事务保护。

如果需要保证多个数据操作在一个事务中，则需要使用事务控制，如下所示：

```java
try {
	FastOrmBase.beginTransaction();
	//do something
	FastOrmBase.commit();
	
} catch (Exception ex) {
	FastOrmBase.rollback();
}
```

如上所示，FastOrm中的事务是通过beginTransaction, commit, rollback等方法进行控制的。

### [etmvc中使用环绕过滤器](https://github.com/gfthr/fastorm/wiki/etmvc%E4%B8%AD%E4%BD%BF%E7%94%A8%E7%8E%AF%E7%BB%95%E8%BF%87%E6%BB%A4%E5%99%A8)

etmvc中支持前置过滤器，后置过滤器和环绕过滤器，前面介绍过前置过滤器了，请参阅《etmvc的过滤器基础》。

环绕过滤器是功能最强的一类过滤器，允许拦截action方法的执行前和执行后，这实际上就是一种AOP。所以通过环绕过滤器，我们可以在action方法执行前和执行后处理一些逻辑，甚至中断action的执行，可以用它做日志处理、异常处理等。

etmvc中创建一个环绕过滤器同前置过滤器有些不同，前置过滤器只要简单在控制器中编写一个方法就行了，环绕过滤器必须是单独的一个类，这个类要求实现AroundHandler接口，或者继承AbstractAroundHandler。我们先来看个简单的环绕过滤器例子：

```java
public class TestAroundFilter implements AroundHandler{
	
	@Override
	public boolean before(Controller controller) throws Exception {
		System.out.println("begin invoke:" + controller.getActionName());
		return true;
	}

	@Override
	public boolean after(Controller controller) throws Exception {
		System.out.println("after invoke:" + controller.getActionName());
		return true;
	}

}
```

其中before和after分别是在action方法执行之前和之后执行，如果返回true则继续后续代码执行，如果返回false则中断后续代码执行，所以如果before返回false将中止action方法的执行。

如此，利用环绕过滤器，我们完全能够控制action方法之前和之后的逻辑，只要在before和after中编写处理逻辑的代码就行了。如若要记录日志，只要在before中记录action开始执行的时间，在after中记录action执行完成的时间，就能够清楚执行那个action，什么时间开始执行，什么时间结束执行，执行了多长时间等。

好了，我们来看看这个环绕过滤器怎样安装到控制器上，看下面的示例：

```java
@AroundFilter(execute=TestAroundFilter.class)
public class HelloController extends ApplicationController{
	public String say() throws Exception{
		return "hello,world";
	}
}
```

用@AroundFilter注解就能将环绕过滤器安到控制器上，注意到这里的execute是类，而前置过滤器和后置过滤器是方法名称。如果需要安多个环绕过滤器，用@AroundFilters就好了。

在上面例子中，我们执行http://localhost:8080/xxx/hello/say时，将在TOMCAT控制台输出：

begin invoke:say

after invoke:say


### [FastOrm中的数据类型映射](https://github.com/gfthr/fastorm/wiki/FastOrm%E4%B8%AD%E7%9A%84%E6%95%B0%E6%8D%AE%E7%B1%BB%E5%9E%8B%E6%98%A0%E5%B0%84)

etmvc中的FastOrm将数据表中的字段映射成模型类的字段，相应的将数据表中的字段类型映射成模型类的字段类型。

在多数情况下，FastOrm能够自动处理从JDBC类型到Java Object类型的映射，此种映射如下表所示：

|JDBC 类型 | Java Object 类型  |
|:-------|:----------------|
|CHAR    | String                 |
|VARCHAR | String              |
|LONGVARCHAR | String          |
|NUMERIC | java.math.BigDecimal|
|DECIMAL | java.math.BigDecimal|
|BIT     | Boolean                 |
|TINYINT | Integer             |
|SMALLINT | Integer            |
|INTEGER | Integer             |
|BIGINT  | Long                 |
|REAL    | Float                  |
|FLOAT   | Double                |
|DOUBLE  | Double               |
|BINARY  | byte[.md](.md)               |
|VARBINARY | byte[.md](.md)            |
|LONGVARBINARY | byte[.md](.md)        |
|DATE    | java.sql.Date          |
|TIME    | java.sql.Time          |
|TIMESTAMP | java.sql.Timestamp|

在类型的映射上可能存在一些需要转换的，比如在MSSQL数据库中定义了一个datetime的字段类型，而在模型类中定义了java.sql.Date类型。按照上表中的映射关系，将无法直接从datetime映射成java.sql.Date，所以需要作些转换。

我们需要为上面的这种转换编写一个转换器，转换器必须实现com.et.ar.Converter接口：

```java
public class DateConverter implements Converter {
	@Override
	public Object convert(Object value) {
		if (value == null) {
			return null;
		}
		String s = value.toString().substring(0, 10);	//取yyyy-mm-dd
		return java.sql.Date.valueOf(s);
	}
}
```

这个转换器将对象value转换成java.sql.Date类型的对象，在上面的转换实现中，我们仅是简单地取前十个字符串，然后调用valueOf进行转换。

最后将这个转换器进行注册登记：

```java
static{
	ConvertUtil.register(new DateConverter(), java.sql.Date.class);
}
```

好了，FastOrm在处理到需要映射成java.sql.Date类型的字段时会调用我们自定义的转换器进行处理。


### [FastOrm中的回调方法](https://github.com/gfthr/fastorm/wiki/FastOrm%E4%B8%AD%E7%9A%84%E5%9B%9E%E8%B0%83%E6%96%B9%E6%B3%95)

etmvc中FastOrm模型对象拥有很多的操作方法，其中有一类称为回调方法，在FastOrm模型对象的生命周期内，回调给予你更多的、更灵活控制能力。回调方法就象一个钩子，它允许在模型对象操作数据的前后执行一段逻辑，这实际就是FastOrm模型对象的AOP编程。

FastOrm模型对象支持的回调方法有：

|回调方法 |执行时机 |
|:----|:----|
|beforeCreate| 对象创建前执行 |
|afterCreate |对象创建后执行 |
|beforeUpdate |对象更新前执行 |
|afterUpdate| 对象更新后执行 |
|beforeSave |对象保存前执行 |
|afterSave |对象保存后执行 |
|beforeDestroy| 对象删除前执行 |
|afterDestroy |对象删除后执行 |

回调方法签名：public void callbackMethodName() throws FastOrmException

我们举个回调方法应用的典型例子，在用户资料管理中，用户的信息除基本的信息外，还包括照片，而照片以文件的形式被保存在某个地方。为保证数据的完整性，在用户资料删除时必须同时删除其关联的照片文件。

我们来看一下用户的模型类定义：

```java
@Table(name="users")
public class User extends FastOrmBase{
	@Id private Integer id;
	@Column private String name;
	@Column private String phone;
	@Column private String filename;
	
	public void afterDestroy() throws FastOrmException{
		String path = getImagePath();
		File file = new File(path);
		if (file.exists() && file.isFile()){
			file.delete();
		}
	}
	
	public String getImagePath(){
		return "d:/temp/" + id + "_" + filename;	//获取照片文件存放路径
	}
	
	//get,set...
}
```

我们重载了afterDestroy，告诉FastOrm框架，在记录删除后将相关的照片文件删除。现在来看调用代码：

```java
User user = User.find(User.class, 1);
user.destroy();
```

我们无须在调用时编写删除照片文件的代码，仅仅将User对象删除就好，User对象会做相应的回调，执行相关的逻辑。

另外，在FastOrm模型对象执行回调方法时是有事务保证的，所以一旦照片文件删除失败，整个对象将执行回滚操作。如此，对于模型对象的调用者来说，这将变得更清晰。

