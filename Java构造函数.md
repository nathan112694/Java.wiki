* 有参构造函数和无参构造函数区别

***

在没有有参构造的时候 ，默认情况下类里面会自定义一个隐式无参构造 ，不需要你自己创建

但当你在类里面定义一个有参的构造的时候 ，默认的无参构造会失效 ，此时你要自己定义一个无参构造

无参构造的作用是：实例化一个对象

有参构造的作用是：初始化类中的属性

***
```java
class Person{
    private int age;
    private String name;
    private String sex;
    
    public Person(String name, String sex, int age ){
        this.name = name;
        this.sex = sex;
        this.age = age;
    }
}
//实例化Person对象时会报错，因为系统默认的无参构造方法被有参构造方法覆盖，编译器不能再提供无参构造方法
//如果此时需要无参构造器，就应该手动添加
```