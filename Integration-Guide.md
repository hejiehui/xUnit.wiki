[Sample POM](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.sample/pom.xml)

Depenency

	<dependency>
		<groupId>com.xrosstools</groupId>
		<artifactId>xunit</artifactId>
		<version>${latest}</version>
	</dependency>

# Demo project
Demo project contains examples for everyone to quickly get started. And showcased numerous features implemented by default unit implementation.

[Demo project](https://github.com/hejiehui/xUnit/tree/master/com.xrosstools.xunit.sample)

## LotteryDrawSample
[LotteryDrawSample](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.sample/src/main/java/com/xrosstools/xunit/sample/LotteryDrawSample.java)演示了如何利Implement a simple lottery processing with minimal development effort by using default units.

## ReferenceTest
[ReferenceTest](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.sample/src/main/java/com/xrosstools/xunit/sample/ReferenceTest.java)
Demonstrated how to reference external or internal unit definitions.

## XunitBasicTest
[XunitBasicTest](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.sample/src/test/java/com/xrosstools/xunit/sample/unit/XunitBasicTest.java)
Demonstrated the usage of general units.

## ParallelTest
[ParallelTest](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.sample/src/test/java/com/xrosstools/xunit/sample/unit/ParallelTest.java)
Demonstrated the use of concurrent units.

# Default implementation
To help developer quickly starts, each behavior component and structural component has a default implementations.

All behavioral component have a common default implementation:

[DefaultUnitImpl](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit/src/com/xrosstools/xunit/impl/DefaultUnitImpl.java)

By define static String constants started with PROP_KEY, DefaultUnitImpl provides user editable attributes for the editor. In case of behavior component, editor shows the following attributes：

![DefaultUnitImpl attribtes](https://oscimg.oschina.net/oscnet/up-4b1108f2955873f63253465fde9ade04219.png) 

DefaultUnitImpl default abilities：

## Default implementation of Validator and Locator
* Allow specifying which field of the context to validate or locate against. To do this, you need to specify EvaluateField. The xunit runtime will first try to match a coresponding getter for the given field name by the Java bean naming convention. If such a getter cannot be found, it will directly access the corresponding property in the Context according to the field name.

* Allow specific which method of the context to validate or locate with. To do this, EvaluateMethod needs to be specified. The xunit runtime will call the given method in the corresponding Context.

## Set the default value for validate
The validateDefault attribute needs to be specified. The xunit runtime will use it when no property or method required for validate is specified.

## Display specific information as a Processor and Converter
### Display given information
The showMessage property needs to be specified. It will be directly displayed during runtime.

### Display application level properties
The showAppProperties property needs to be specified. Property names are separated by ','.

## Purpose of default implementation 
If the user provides a well-defined Context, this default implementation can provide the functions of Valiator and Locator. Equivalent to covering 50% of the functionality of four behavioral components, including Processor and Converter. Users can focus on the development of Processors and Converters, thereby reducing workload and improving development efficiency.

Check out how it really works here:

[Unit Test](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit.sample/src/test/java/com/xrosstools/xunit/sample/unit/DefaultUnitImplTest.java)