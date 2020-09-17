[参考样例POM](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.sample/pom.xml)

Depenency

	<dependency>
		<groupId>com.xrosstools</groupId>
		<artifactId>xunit</artifactId>
		<version>0.9.2</version>
	</dependency>

repository

	<repositories>
		<repository>
			<id>xtools-repo</id>
			<url>https://raw.github.com/hejiehui/xtools-repo/mvn-repo/</url>
			<snapshots>
				<enabled>true</enabled>
				<updatePolicy>always</updatePolicy>
			</snapshots>
		</repository>
	</repositories>

# Demo project
Demo包含了简单的示例，方便大家迅速的上手。并展示了缺省实现的众多功能。

[Demo项目](https://github.com/hejiehui/xUnit/tree/master/com.xrosstools.xunit.sample)

## LotteryDrawSample
[LotteryDrawSample](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.sample/src/main/java/com/xrosstools/xunit/sample/LotteryDrawSample.java)演示了如何利用缺省单元实现，以最小的开发工作量完成一个实际的功能。

## ReferenceTest
[ReferenceTest](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.sample/src/main/java/com/xrosstools/xunit/sample/ReferenceTest.java)
演示了如何引用外部或内部的其他单元定义

## XunitBasicTest
[XunitBasicTest](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.sample/src/test/java/com/xrosstools/xunit/sample/unit/XunitBasicTest.java)
演示了一般单元的使用方法

# Default实现
为了方便大家迅速上手，在编辑器里面添加的每一个行为组件和结构组件都有缺省的实现。
其中所有行为组件都有一个共同的缺省实现:

[DefaultUnitImpl](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit/src/com/xrosstools/xunit/impl/DefaultUnitImpl.java)

DefaultUnitImpl通过定义PROP_KEY开头的静态String常量来提供可以被编辑器识别和显示。如果行为组件是DefaultUnitImpl，则编辑器会如下显示其属性值：

![DefaultUnitImpl可编辑属性](https://oscimg.oschina.net/oscnet/up-4b1108f2955873f63253465fde9ade04219.png) 


DefaultUnitImpl的缺省功能包括：

## 缺省的Validator和Locator实现
* 允许指定按照Context里面特定字段做validate或locate。需要指定evaluateField。运行时，先根据给出的字段名去匹配符合java bean命名规范的getter，如果找不到则按照字段名直接访问Context里面对应的属性。
* 允许指定调用Context里面特定方法做validate或locate。需要指定evaluateMethod。运行时，根据给出的名字调用对应的Context里面的方法

## 设置validate的缺省值
需要指定validateDefault属性。运行时，在没有指定validate需要的属性或者方法的时候，直接返回该值。

## 作为Processor和Converter时显示特定信息
### 显示给定的信息
需要指定showMessage属性。运行时直接显示给定的内容

### 显示应用级别属性
需要指定showApplicationProperties属性。属性名之间","隔开。

## 意义
如果用户提供定义良好的Context，这个缺省实现可以提供Valiator和Locator的功能。相当于覆盖了包括Processor和Converter在内的四个行为组件的50%功能。用户可以仅仅专注于Processor和Converter的开发，从而减少工作量，带来开发效率的提升。

具体实际效果可以参考：

[单元测试](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.sample/src/test/java/com/xrosstools/xunit/sample/unit/DefaultUnitImplTest.java)