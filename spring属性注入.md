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

set方法注入

有参数构造注入（重要）




