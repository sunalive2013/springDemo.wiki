1、加载spring核心配置文件

ApplicationContext context=
                new ClassPathXmlApplicationContext("bean1.xml");

（1）需要new一个ApplicationContext对象，功能可以实现，效率太低。
解决办法：把加载配置文件和创建对象过程，在服务器启动阶段解决。

2、实现服务器加载原理

   两个技术：（1）ServletContext对象
            （2）监听器：监听ServletContext对象什么时候用到

（3）具体使用

* 在服务器启动时，为每一个项目创建一个ServletContext对象
* 在ServletContext对象创建时候，使用监听器，来监听ServletContext对象在什么时候创建
* 使用监听器监听到ServletContext对象创建时候，加载spring配置文件，把配置文件配置对象进行创建
* 把创建出来的对象放到ServletContext域对象中，使用setAttribute方法；
获得对象时，在ServletContext域对象中使用getAttribute方法





