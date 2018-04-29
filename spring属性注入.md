# 在java中的三种方式

1、使用set方法

`public class User {

     pirvate String name；

     public void setName(String name){

         this.name = name;

     }

}

User  user = new User();

user.setName("123");

`

2、使用有参构造注入

`
public class User {

     pirvate String name；

     public User(String name){

         this.name = name;

     }

 }

 User user = new User("123");

`

3、使用接口注入
`public interface Dao{

   public void delete(String name);

}

public class DaoImpl implements Dao{

   pirvate String name;

   public void delete(String name){

       this.name=name;

   }

}
`
# 在spring只支持前两种方式：

## set方法注入
`<!--使用set方法注入-->

    <bean id="book" class="cn.itcast.property.Book">

        <property name="bookname" value="123">


        </property>

    </bean>`


## 有参数构造注入（重要）

`    <!--使用有参数构造注入属性-->

    <bean id="demo1" class="cn.itcast.property.PropertyDemo1">

        <constructor-arg name="name" value="12">

        </constructor-arg>

    </bean>`

## **注入对象类型属性(重要)**

1、创建service类和dao类

`<!--使用set方法注入对象类型属性-->

    <!--1、配置service和dao对象-->

    <bean id="userDao" class="cn.itcast.ioc.UserDao"></bean>

    <bean id="userService" class="cn.itcast.ioc.UserService">

        <!--
            注入dao对象

            注入对象不能使用value，而使用ref属性
        -->

        <property name="userDao" ref="userDao"></property>
        
    </bean>`

## P名称空间的注入

<?xml version="1.0" encoding="UTF-8"?>

<beans xmlns="http://www.springframework.org/schema/beans"

       xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"

       **xmlns:p="http://www.springframework.org/schema/p"**

       xsi:schemaLocation="http://www.springframework.org/schema/beans

 http://www.springframework.org/schema/beans/spring-beans.xsd">

。。。

package cn.itcast.property;

public class Person {

    private String pname;

    public void setPname(String pname){
        this.pname = pname;
    }

    public void test1(){
        System.out.println("person..."+pname);
    }

}

。
。
。
  <!--p名称空间注入-->
    <bean id="person" class="cn.itcast.property.Person" p:pname="lucy"></bean>

## 复杂数据注入


    private String[] arrs;
    private List<String > list;
    private Map<String,String> map;
    private Properties properties;

    public void setArrs(String[] arrs){
        this.arrs=arrs;
    }
    public void setList(List<String> list){
        this.list=list;
    }
    public void setMap(Map<String,String> map){
        this.map=map;
    }
    public void setProperties(Properties properties){
        this.properties=properties;
    }

XML中

<bean id="person2" class="cn.itcast.property.Person">

1、数组类型

<!--数组注入-->

        <property name="arrs">

            <list>

                <value>小李</value>

                <value>小刘</value>

                <value>小孙</value>

            </list>

        </property>

2、list集合

 <!--list注入-->

        <property name="list">

            <list>

                <value>小李l</value>

                <value>小刘l</value>

                <value>小孙l</value>

            </list>

        </property>

3、map集合

        <!--map-->

        <property name="map">

            <map>

                <entry key="a" value="小李m"></entry>

                <entry key="b" value="小刘m"></entry>

                <entry key="c" value="小孙m"></entry>

            </map>

        </property>

4、properties类型（属性类型）

<!--properties-->

        <property name="properties">

            <props>

                <prop key="driverclass">com.mysql.jdbc.driver</prop>

                <prop key="username">root</prop>

                <prop key="password">123456</prop>

            </props>

        </property>

