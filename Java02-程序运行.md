### Task1 单文件代码结构
#### 
![alt text](image.png)
###### [1]代码的四个部分
1）
```Java
package com.Example
```
>解释：这个是包(package)声明,定义了当前Java文件所属的包

>什么是包：
Java中用于组织和管理类的一种机制，本质上对应操作系统中的文件夹


>包的作用：
1.避免命名冲突，使不同的包下可以有不同的类
2.便于查找所需的文件
3.访问控制，确定不同包之间的级别

2）导入语句
```Java
import com.Example.tool.Print
```
>解释:  该代码告诉编译器，在当前类要使用 com.Example.tool 包下的 Print类

>作用：简便书写，避免在代码中每次使用另一个包下的类时都要写完整的类名————Print.print(...) VS com.Example.tool.Print.print(...)

3）主类定义
```Java
public class HelloWorld{
    public static void main(String[]args){...}
}
```
>解释：这个是程序的主类，public表示该类可以被其他包完全访问，类名必须与文件名完全一致

>main 函数

首先
```Java
 public static void main(String[]args)
```
是Java程序的入口点，当JVM运行程序时，由此开始
>public：表示可以被JVN访问

>static: 表示属于类本身，而不是类的某个实例对象，可以直接被JVM调用

>void: 表示不返回任何值(这与C语言很像)

>String[ ]args: 这是main函数的参数，接收从命令行传入的参数。args是一个字符串数组(String类型的数组)

4）内部类/辅助类定义
```Java
class Test{
    public static void test(){
        Print.print("Hello World");
    }
}
```
>解释：这里定义了个名为 Test 的类，因为没有 public 的修饰，所以是一个包级私有的类，仅可在 com.Example 包内被访问。


>总结：单文件java程序的基本结构
>1.包声明：package命名
>2.导入语句：import 包名,类名 or import包名,*(导入整个包)
>3.类定义：至少一个，且必须有一个类包含正确的 main 方法作为程序入口；文件名必须与这个包含 main 方法的 public 类的类名一致
>4.方法实现：在类中实现

#### 代码运行
![alt text](image-1.png)

### Task 2 多文件Java项目
直接上图
![alt text](image-2.png)





