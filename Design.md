# Ideas behind the design 

The working mode of any system, module, or processing unit can be simplified as an IPO model, which converts a certain input into a certain output through actions defined by the module:

input --> process --> output

Due to the fact that there is no essential difference between input and output based on the attributes of the data itself, Xunit abstracts the input/output data as an interface named Context .

	package com.xrosstools.xunit;

	public interface Context {
	
	}


Next, the transformation behavior between input and output is defined as an interface, which is called behavior component.

The most basic Converter interface is to convert input Context into output Context.

If the input and output are of the same specific type (the specific implementation class of Context), the Converter interface can be simplified as the Processor interface. That is, only receiving input Context without returning a value. Use Processor if you only need to process with properties of the input Context.

Due to the division of functions, it is necessary to combine multiple behavioral components into a larger structure, which is called structural components.

Connect different Converters or Processors in sequence, allowing Context to flow from the first processing unit to the last processing unit, in order to complete a series of actions. The most basic structure is the structural component Chain.

If you need to choose between two behavioral components, you need to make a judgment on the Context. This behavioral component that encapsulates the judgment is another variant of the Converter, the Validator. The validator performs a judgment operation on the Context and returns an output of Boolean type. With the Validator, it is possible to combine structural components such as BiBranch.

Similarly, sometimes we need to choose between multiple behavioral components based on Context, and this component that encapsulates the selection behavior is another variant of Converter, Locator. The Locator identifies and evaluates the identifier of the Context, and returns an output of type String. With the Locator, you can combine it into a branch structure component.

Based on the Validator and individual behavioral components, we can also construct While Loop and Do While Loop structural components to complete loop operations for pre or post conditional judgments.

If you want to reuse an existing behavioral component, but the interface is different from what we need, you can use an adapter to adapt it

If you want to modify a component, you can use the Decorator component. The behavior of the decorator is automatically consistent with the decorated component.

如果需要在两个行为组件之间选择一个，则需要对Context进行判断，这种封装了判断的行为组件就是Converter的另外一个变种Validator。Validator对Context进行判断操作，返回的是一个Boolean类型的输出。有了Validator，即可以组合成BiBranch这种结构组件。

同理，有时我们需要基于Context在多个行为组件之间进行选择，这种封装了选择行为的组件就是Converter的另一个变种Locator。Locator对Context进行标识符的识别判断，返回的是一个String类型的输出。有了Locator，即可组合成Branch这种结构组件。

基于Validator和单个行为组件，我们还可以构建While Loop和Do While loop结构组件，完成前置或后置条件判断的循环操作。

如果希望复用某个已有的行为组件，但接口与我们需要的不一至则可以通过Adapter来做适配

如果希望对某个组件做修饰，可以使用Decorator组件。Decorator的行为自动与被修饰的组件保持一致。

# 组件
xunit的组件可以分为行为组件和结构组件。行为组件定义针对Context能做的处理；结构组件则对行为组件进行组合，将多个行为组件结合为更大，结构更复杂的行为组件。与行为组件不同的是，结构组件的行为模式需要手工指定，缺省是Processor。

## 行为组件

### processor
对Context进行处理，但没有返回值

    public interface Processor extends Unit{
    	void process(Context ctx);
    }

![processor](https://oscimg.oschina.net/oscnet/up-d6a71a9bf97e1adde9b31bc1e8d427f3c3c.png)

### converter
对传入的context进行转换，转变为新的Context。也可以返回原来的Context

    public interface Converter extends Unit{
    	Context convert(Context inputCtx);
    }

![converter](https://oscimg.oschina.net/oscnet/up-9fa7b28552b1c4f815b556e4139460acce0.png)

### validator
对Context进行true或者false的判断

    public interface Validator extends Unit{
    	boolean validate(Context ctx);
    }

### locator
对Context进行分类的判断。支持缺省值

    public interface Locator extends Unit{
    	String locate(Context ctx);
    	void setDefaultKey(String key);
    	String getDefaultKey();
    }

### dispatcher
对Context进行复制，分发，以及合并

    public interface Dispatcher extends Unit{
        void setCompletionMode(CompletionMode mode);
        CompletionMode getCompletionMode();
    
        void setTimeout(long timeout);
        long getTimeout();
    
        void setTimeUnit(TimeUnit timeUnit);
        TimeUnit getTimeUnit();
    
        Map<String, Context> dispatch(Context inputCtx, Map<String, TaskType> taskInfoMap);

        // For CompletionMode.none, the results will be empty list
        Context merge(Context inputCtx, List<Context> results);
    
        Context onInvokeError(Map<String, Context> dispatchedContexts, Exception exception);
    
        Context onTaskError(Context taskCtx, Exception exception);
    }

每个分支可以指定Task Type属性，目前一共有三种：

* normal：普通的任务，是否必须完成根据CompletionMode来决定
* mandatory：必须完成的任务，与critical CompletionMode配合
* standalone：单独执行的任务。无需关注是否完成，不参与dispatcher的merge操作

CompletionMode是并发任务的执行方式，目前有四种：

    public enum CompletionMode {
        all,
        any,
        critical,
        none;
    }

* all: normal的全部执行完毕
* any: 任意normal执行完毕
* critical: 全部mandatory执行完毕
* none：调用所有的分支并且不等待返回既执行下面的操作

## 结构组件

### chain
对内部的unit顺序调度处理。Context将被顺序处理。

![chain](https://oscimg.oschina.net/oscnet/up-ad6a65ac20d568a075af4211ad4c1ac9a60.png)

### if-else
通过Validator决定调用内部那个unit。也即BiBranch

![ifelse](https://oscimg.oschina.net/oscnet/up-298a8dfd7c7adff16790c3eb2bf8d779e7d.png)

### branch
通过Locator判断调度内部那个unit

![branch](https://oscimg.oschina.net/oscnet/up-02702165405deccaee568da200e45679a69.png)

### parallel branch
通过Dispatcher并发调度部分或全部unit

![parallel branch](https://oscimg.oschina.net/oscnet/up-6d63e1242208f7ef3f501aa0b1cc59e14cf.png)

### while loop
通过Validator判断的while结构

![while](https://oscimg.oschina.net/oscnet/up-c61c751366007f825280ead87ad3f2e1e2b.png)

### do while loop
通过Validator判断的do while结构

![dowhile](https://oscimg.oschina.net/oscnet/up-0e9c4bb2065107aaa89dcca3359e5c44b62.png)

### decorator
在操作前后处理

    public interface Decorator extends Adapter {
    	/**
	     * Extends this method to provide decoration before decorated unit executed
	     * @param ctx
	     */
	    void before(Context ctx);
    
    	/**
	     * Extends this method to provide decoration after decorated unit executed
	     * @param ctx
	     */
	    void after(Context ctx);
    }

![decorator](https://oscimg.oschina.net/oscnet/up-8c8aaeddd6ecc8dc5475f44263d16f7781d.png)

### adapter
将某种unit的行为转换为另一种

    public interface Adapter extends Unit{
    	void setUnit(Unit unit);
    }

![adapter](https://oscimg.oschina.net/oscnet/up-e1c8cf0f506b505fde3a8f508119b20d3b0.png)

## 单元引用
如果流程图比较复杂，可以把图的某些部分抽离出来成为单独的图，然后再原图上进行引用。xunit会缺省的把与当前xunit文件同一个目录下的其他xunit文件识别出来作为可以选择的模块。

例如：

![refer](https://oscimg.oschina.net/oscnet/up-1648bc6c3218845f47d359e2e597d532801.png) 

如果这个单元已经选择了某个xunit文件，则会在已选择的模块前面显示标记。
![refer](https://oscimg.oschina.net/oscnet/up-883da751c52ea898d12fab2d031698a8310.png) 

如果要选择的模块与当前文件不是同一个目录，可以通过“Reference to module”对话框指定具体路径。

选择了某个模块后，其内部可选的单元会都列出来。已经选上的会有标记
![refer](https://oscimg.oschina.net/oscnet/up-10298ec5b8505ac3516391949414dd10141.png) 

如果没有选择任何外部模块，缺省情况下会显示当前模块所有可以被当前被选中的单元引用的单元
![refer](https://oscimg.oschina.net/oscnet/up-b300e5461e423a5274452bdfe869ae43428.png) 

## 属性自动识别
任何组件只要定义了PROP_KEY开头的静态String常量，则在通过编辑器打开后，其定义的常量的内容可以被编辑器识别和显示为该组件可配置的属性。这些属性会通过UnitPropertiesAware接口在组件被创建时设置进去。

例如DefaultUnitImpl的属性定义：

     * public static final String constant with name start with PROP_KEY will be displayed 
     * in "Set property" context menu
     */
    public static final String PROP_KEY_SHOW_MESSAGE = "showMessage";
    public static final String PROP_KEY_SHOW_FIELDS = "showFields";
    public static final String PROP_KEY_SHOW_APP_PROP = "showApplicationProperties";
    
    // The method take higher priority
    public static final String PROP_KEY_EVALUATE_METHOD = "evaluateMethod";
    public static final String PROP_KEY_EVALUATE_FIELD = "evaluateField";

    public static final String PROP_KEY_VALIDATE_DEFAULT = "validateDefault";

这些属性在编辑器中可以显示出来：

![DefaultUnitImpl可编辑属性](https://oscimg.oschina.net/oscnet/up-82c0c2aa7f2013e67e4ec3adbcd80635af7.png) 

这样做的好处是可以让组件自解释，方便其他用户集成。当然没有定义，用户也可以在任何时候自行创建。

## 结构不一致处理
结构组件一般要求其内部包含的行为组件与结构组件自身定义的行为模式一致。不一至的情况下，可以通过Adapter来保持一致。为高效的复用现有组件，避免频繁的配置大量简单重复的Adapter，结构组件内置了简单的适配机制。以Chain为例：

如果Chain的行为模式是Converter，而Chain中包含Processor，则Processor的输入Context会当作Convert的结果传递到下一个单元。

如果Chain的行为模式是Processor，而Chain中包含Converter，则Converter的convert方法会被调用，但是转化的输出Context则会被丢弃。最开始输入的Context会传递到下一个单元。

[逻辑实现](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit/src/com/xrosstools/xunit/impl/BaseCompositeImpl.java)
