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

If you need to choose between two behavioral components, you need to make a judgment on the Context. This behavioral component that encapsulates the judgment is another variant of the Converter, the Validator. The validator performs a judgment operation on the Context and returns an output of Boolean type. With the Validator, we can easily get structural components such as BiBranch.

Similarly, sometimes we need to choose between multiple behavioral components based on Context, and this component that encapsulates the selection behavior is another variant of Converter, Locator. The Locator identifies and evaluates the identifier of the Context, and returns an output of type String. With the Locator, we get structure component like Branch.

Based on the Validator and individual behavioral components, we can also construct While Loop and Do While Loop structural components to complete loop operations for pre or post conditional judgments.

If you want to reuse an existing behavioral component, but the interface is different from what we need, you can use an Adapter to adapt it

If you want to decorate a component, you can use the Decorator. The behavior of the decorator is automatically consistent with the decorated component.

# Complonents definition
The components of Xunit can be divided into behavioral components and structural components. The definition of behavioral components defines the processing that can be done for Context; On the other hand, Structural components combine behavioral components, combining multiple behavioral components into larger and more complex behavioral components. Unlike behavior components, the behavior mode of structural components needs to be manually specified, with the default being Processor.

## Behavioral components

### Processor
Processing input Context without returning a value

    public interface Processor extends Unit{
    	void process(Context ctx);
    }

![processor](https://oscimg.oschina.net/oscnet/up-d6a71a9bf97e1adde9b31bc1e8d427f3c3c.png)

### Converter
Convert the incoming context into a new one. Of cause, you still can return the original Context.

    public interface Converter extends Unit{
    	Context convert(Context inputCtx);
    }

![converter](https://oscimg.oschina.net/oscnet/up-9fa7b28552b1c4f815b556e4139460acce0.png)

### Validator
Judge whether Context is true or false

    public interface Validator extends Unit{
    	boolean validate(Context ctx);
    }

### Locator
Classify the Context. Support default value

    public interface Locator extends Unit{
    	String locate(Context ctx);
    	void setDefaultKey(String key);
    	String getDefaultKey();
    }

### Dispatcher
Copy, distribute, and merge Context for parallel processing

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

Each branch can specify the Task Type attribute, and there are currently three types:

* Normal: Whether a regular task must be completed depends on the CompletionMode
* Mandatory: Tasks that must be completed in conjunction with critical CompletionMode
* Standalone: A task that is executed independently. No need to pay attention to completion and do not participate in the merge operation of the dispatcher

CompletionMode speicies how concurrent tasks to be executed, currently we have four types:

    public enum CompletionMode {
        all,
        any,
        critical,
        none;
    }

* All: All normal execution completed
* Any: Any normal execution completed
* Critical: All mandatory execution completed
* None: Call all branches and proceed with the following operations without waiting for a return

## Structural components
### Chain
Sequential scheduling internal units to ensure Context is processed sequentially.

![chain](https://oscimg.oschina.net/oscnet/up-ad6a65ac20d568a075af4211ad4c1ac9a60.png)

### If-else
Determine which internal unit to call by the Validator. Also known as BiBranch.

![ifelse](https://oscimg.oschina.net/oscnet/up-298a8dfd7c7adff16790c3eb2bf8d779e7d.png)

### Branch
Determine which internal unit to call by the Locator

![branch](https://oscimg.oschina.net/oscnet/up-02702165405deccaee568da200e45679a69.png)

### Parallel branch
Concurrently scheduling some or all units by the Dispatcher

![parallel branch](https://oscimg.oschina.net/oscnet/up-6d63e1242208f7ef3f501aa0b1cc59e14cf.png)

### While loop
The while structure determined by the Validator

![while](https://oscimg.oschina.net/oscnet/up-c61c751366007f825280ead87ad3f2e1e2b.png)

### Do while loop
The do while structure determined by the Validator

![dowhile](https://oscimg.oschina.net/oscnet/up-0e9c4bb2065107aaa89dcca3359e5c44b62.png)

### Decorator
Processing before and after the decorated component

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

### Adapter
Convert the behavior of one unit to another

    public interface Adapter extends Unit{
    	void setUnit(Unit unit);
    }

![adapter](https://oscimg.oschina.net/oscnet/up-e1c8cf0f506b505fde3a8f508119b20d3b0.png)

## Unit reference

If the flowchart is relatively complex, we can extract some parts of the diagram into a separate diagram, and then referenced on the original diagram. By default, Xunit can identify other Xunit files in the same directory as the current Xunit file as optional modules.

For example:

![refer](https://oscimg.oschina.net/oscnet/up-1648bc6c3218845f47d359e2e597d532801.png) 

If an Xunit file has already been selected for this unit, a marker will be displayed in front of the selected module.
![refer](https://oscimg.oschina.net/oscnet/up-883da751c52ea898d12fab2d031698a8310.png) 

If the module to be selected is not in the same directory as the current file, you can specify the specific path through the "Reference to Module" dialog.

After selecting a certain module, its internal available units will be listed. Selected items will be marked
![refer](https://oscimg.oschina.net/oscnet/up-10298ec5b8505ac3516391949414dd10141.png) 

If no external module is selected, by default, all units of the current module that can be referenced will be displayed
![refer](https://oscimg.oschina.net/oscnet/up-b300e5461e423a5274452bdfe869ae43428.png) 

## Automatic attribute recognition

Any static String constant starting with PROP_KEY defined in a Component can be recognized as a configurable property of the component by the editor. These properties will be set through the UnitPropertiesAware interface when the component is created.

For example, the attribute definition of DefaultUnitImpl:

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

These attributes can be displayed in the editor:

![The editable properties of DefaultUnitImpl](https://oscimg.oschina.net/oscnet/up-82c0c2aa7f2013e67e4ec3adbcd80635af7.png) 

The advantage of doing so is that it allows the component to self interpret and facilitate integration with other users. Of course, users can create any definition at any time.

## Structural inconsistency handling

Structural components generally require the behavior components contained within them to be consistent with the behavior patterns defined by the structural components themselves. In not the cases, we can use adapters to maintain the consistency. In order to efficiently reuse existing components and avoid frequent configuration of a large number of simple and repetitive adapters, structural components have built-in simple adaptation mechanisms. Taking Chain as an example:

If the behavior mode of Chain is Converter, and Chain contains a Processor, the input Context of the Processor will be passed to the next unit as the result of Convert.

If the behavior mode of Chain is Processor and Chain contains a Converter, the Converter's convert method will be called, but the converted output Context will be discarded. The initially entered Context will be passed to the next unit.

[Implementation](https://github.com/hejiehui/xUnit/blob/master/com.xrosstools.xunit/src/com/xrosstools/xunit/impl/BaseCompositeImpl.java)