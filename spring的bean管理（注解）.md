### 注解的写法 @注解名称（属性名称=属性值）

### 注解使用在类上面，方法上面和属性上面


# spring注解开发准备

1、导入jar包

2、创建类、方法

3、创建spring

（1）做spring的ioc注解开发，引入新的约束

<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"

    xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

    xmlns:context="http://www.springframework.org/schema/context" xsi:schemaLocation="
        
http://www.springframework.org/schema/beans http://www.springframework.org/schema/beans/spring-beans.xsd
        
http://www.springframework.org/schema/context http://www.springframework.org/schema/context/spring-context.xsd"> 

<!-- bean definitions here -->

</beans>

（2）在spring配置文件中，开启注解配置

例如annation.xml中开启

  <!--开启注解扫描

        (1)到包里扫描类、方法、属性上面是否有注解

    -->

    <context:component-scan base-package="cn.day2"></context:component-scan>

    <!--开启注解扫描

            只扫描属性上面的注解

        -->
    <context:annotation-config></context:annotation-config>

# 用注解创建对象

@Component(value = "User")  //<bean id="User" class="" />

public class User {

    public void add(){

        System.out.println("add......");

    }

}

## 常用注解（记住）
@Component（作用在类上）

@Repository：用于对DAO实现类进行标注(持久层)。

@Service：用于对Service实现类进行标注(业务层)。

@Controller：用于对Controller实现类进行标注(WEB层)。

这四个注解的功能都是一样的，都是创建对象，只是为了让标注类用途明确

## 创建多实例对象

@Scpoe

@Scope(value = "prototype")

# 用注解注入属性

方法一：使用  @Autowired
1、创建service类，再创建dao类，在service获得dao类

//    1、定义dao类型，在dao属性上面使用注解完成对象注入，而不用set方法,使用Autowired

    @Autowired

    private UserDao userDao;

2、调用service类方法，同时也会调用dao类的add方法

UserService2 userService2=(UserService2)context.getBean("userService2");

userService2.add();

方法二:使用 @Resource，一样可以实现

    @Resource(name = "userDao2")  //name为需要入住对象的id，也就是在@component里写的内容
    private UserDao2 userDao2;

# 配置文件和注解的混合使用

1、创建对象操作使用配置未见方式实现

使用xml方式创建bean
  
<!--配置对象-->
    
<bean id="bookService" class="cn.day2.itcast.xmlanno.BookService"></bean>
   
 <bean id="bookDao" class="cn.day2.itcast.xmlanno.BookDao"></bean>
   
 <bean id="ordersDao" class="cn.day2.itcast.xmlanno.OrdersDao"></bean>

   


2、注入属性的操作使用注解方式实现

属性注入，使用注解方式
   
 //得到ordersdao和bookdao对象
  
  @Resource(name = "ordersDao")
  
  private OrdersDao ordersDao;

  
  @Resource(name = "bookDao")
  
  private BookDao bookDao;



 