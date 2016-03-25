
## 语言特性

### switch语句使用String
使用String需要注意其值不能为null, 否则会抛出NullPointException异常

### 数字字面量可使用下划线
这主要是为了数字阅读方便.比如:

```
long debitCard = 1234_5678_9876_5432L;
```
下划线使用注意:
-  下划线不能放在开头或结尾
-  下划线不仅能用于10进制的数字.比如
	```
	int commandInHex = 0xE_23D5_8C_7;
	int commandInBinary = 0b1110_0010001111010101_10001100_0111;
	```

### 使用try-with-resource
jdk7中提供了如下的try方式, 可在catch或finally模块中自动调用AutoCloseable接口方法:
```
try(
//这里创建的对象会自动释放
){

}catch(){

}finally{

}
```

使用try-with-resource这种方式, 需要注意:
- 在try模块创建的对象异常也需要捕获
- 自定义这种方式需要实现AutoCloseable接口.在AutoCloseable接口实现中抛出的异常可通过Exception.getSuppressed()获取到(如果异常构造函数中enableSuppression为true) .其调用顺序依照对象析构顺序(即后定义的对象先析构, 先定义的对象后析构)
- AutoCloseable接口虽然规范不要求是幂等的, 但我们实现时最好是幂等的(即可被多次调用)

### 多个异常同时捕获
当多个捕获异常的处理方式一致时, 我们可以使用这种方式. 使用竖线(|)区分不同的异常

### 异常重新抛出类型检测

### 使用钻石操作符(<>)来进行类型推测
这种方式精简了代码, 尤其对于复杂的泛型推断, 可如下写:
```
List<Map<String, List<String>> stringList = new ArrayList<>();
```

### @SafeVarargs
@SafeVarargs用于可变参数的优化. Java 7之前在使用可变长参数的方法时，如果参数传递的是不可具体化的类型（如泛型类型List<String>）会产生警告信息，如果希望进制该警告，需要使用@SuppressWarnings("unchecked")注解进行声明，Java 7中，如果开发人员确信某个使用了可变长参数的方法在与泛型类一起使用时不会出现类型安全问题，就可以使用@SafeVarargs注解来声明。注意该注解只能用于可变长参数的方法或者构造方法，并且方法必须声明为static或final。