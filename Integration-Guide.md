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

[Demo](https://github.com/hejiehui/xUnit/tree/master/com.xrosstools.xunit.sample)

# Default实现
为了方便大家迅速上手，在编辑器里面添加的每一个行为组件和结构组件都有缺省的实现。
其中所有行为组件都有一个共同的缺省实现:

[DefaultUnitImpl](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit/src/com/xrosstools/xunit/impl/DefaultUnitImpl.java)

DefaultUnitImpl的缺省功能包括：

## 按照字段做validate

## 按照方法做validate

## 按照字段做locate

## 按照字段做locate

## 显示给定的字段

## 显示给定的信息

## 显示应用级别属性

## 设置validate的缺省值


