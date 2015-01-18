The framework is not complete as there will be the need to add further functionalities (e.g. machine learning, artificial intelligence and data processing algorithms) at some point in time. Thus, providing the means to easily add new modules as well as other components is essential. Developers can make use of this option to implement their domain-specific functionalities and thus contribute to the framework. The remainder of this section describes various ways in which the framework can be extended. A concise summary of these possibilities is given hereafter.

* **[Adding Modules](#adding-modules)**: One of the most obvious and most frequently performed use-cases (with respect to extending the framework) is the adding of modules. This is where filters as well as all sorts of machine learning and artificial intelligence algorithms can be implemented.
* **[Wrapping and Decorating Modules](#wrapping-and-decorating-modules)**: A likely rarely performed use-case is the addition of wrapping and decorating modules. This type of module will be added whenever a new functionality, which could in principle be applied to any other module (e.g. logging of input and output data, measuring frequency of input / output values or measuring the processing times of a module) is added to the framework.
* **[Data Sources and Sinks](#data-sources-and-sinks)**: Describes a use-case in which a new data format or a new way of retrieving / storing data is added to the framework. This is expected to be performed occasionally. Support for proprietary data formats and the like can be added here.
* **[Links](#links)**: Another occasionally performed use-case is the addition of new links (i.e. the means of data transportation between two modules). This can be used to implement specific data buffering behaviors, which are not covered by the default implementation in the framework.
* **[Functions Across the Entire Graph](#functions-across-the-entire-graph)**: This represents a use-case that is expected to be moderately often utilized. It allows adding new analysis mechanisms as well as general functionalities or operations that operate on a graph of modules (e.g. determining root or leaf nodes, checking for loops, etc.).
* **[Alternative Traversal Methods](#alternative-traversal-methods)**: One of the most infrequently performed used options is the addition of new traversal methods to the framework. These traversal methods are usually used in conjunction with methods described in ``[Functions Across the Entire Graph](#functions-across-the-entire-graph)''. If the default traversal methods do not provide access in the expected way or order, then this is where new orderings can be realized.


## Adding Modules
Probably the most obvious way of extending the framework is adding new data processing modules as needed. Here ``data processing module'' refers to any algorithms or functionality that is capable of generating data, manipulating data, transforming data or absorbing data. This can range from simple moving average computations, function generation to writing data in a database. It is very likely, that the necessity for adding new modules will arise at some point in the future.

In general it is sufficient to implement the _Processor_ interface. However, in most cases it will suffice to actually extend _ProcessorAdapter_. Latter suggestion already provides a partial implementation of the _Processor_ interface. In particular, parameterization (i.e. getting and setting parameters) is already taken care of. Unless it is necessary to create an alternative implementation for manipulating parameters, latter option (i.e. extending _ProcessorAdapter_) should be preferred. It is the easiest way to add a new module, because it only requires to implement a single method called _process_.

The _process_ method does not directly provide a set of return values. Instead, it accepts a set of input values and manipulates a set of output values. The entity that calls the _process_ method ensures the availability of input values and an empty set of output values. The module itself has the flexibility to ignore input values and is not required to provide any output values. If a module does choose to ignore input values, it still has the option to generate output values. This can be useful for generating data (e.g. reading from a file, querying a database or generating function values) which can then be used by other modules. If, on the other hand, a module decides to process input values, it should not manipulate them as this can have negative effects on other modules. This also includes adding and removing from the set of input values. However, the module can still decide provide output values but is not required to do so. Latter case would be useful when writing the data to a file or database. On the other hand, the former case (processing input data and providing output data) would be considered the normal case. An example for such a behavior is demonstrated [here](https://github.com/claasahl/MOSIS/blob/develop/src/main/java/de/claas/mosis/processing/debug/Forward.java). It highlights a module that forwards its input values as long as they fulfil certain conditions, which can most easily be done by extending _ProcessorAdapter_.

Additionally there is always the option to extend any existing module. This is particularly useful if a module already behaves in almost the expected way. Regardless, whether _ProcessorAdapter_ or any other existing module is used as template, the _process_ method must execute as fast as possible. The method may ba called serveral thousand times per seconds (or more). Thus long running tasks should be avoided.

### Related Design Problems:
* [[Which functionality must a module provide?|structure-and-design-of-modules#which-functionality-must-a-module-provide]]
* [[How do these objects (i.e. Configurable, Relation, Condition) work together?|structure-and-design-of-modules#how-do-these-objects-ie-configurable-relation-condition-work-together]]


## Wrapping and Decorating Modules
Certain situations may require a dynamic analysis of data passing through a module, while other situations may require dynamic extension of the functionality or responsibility of some module. In all of these cases it is useful to create a module that is capable of wrapping (or decorating) an existing module. Concrete examples are modules that log input and output values or simply ensure the validity of input data before they are being passed into the actual module in order to avoid faulty behavior of the wrapped module. It should be stressed that this kind of module can be combined or can be used with any other module in the framework. This includes other wrapping and decorating modules as well.

The framework already provides the means to create such modules. Although they can be implemented by hand (see ``[Adding Modules](#adding-modules)''), the easiest way is to extend the _DecoratorProcessor_ class. In doing so, developers are able to perform any extra operations before and after the wrapped module is called. The _DecoratorProcessor_ itself implements the _Processor_ interface by simply forwarding all interface calls to a wrapped / decorated module. Some decorating modules may even want to decide not to call the wrapped module (this only makes sense for a selected few methods).

However, if one wanted to generate statistics on the processing time that some module requires, then this can be most easily done by extending _DecoratorProcessor_. An examples that demonstrates the addition of a decorating module is shown [here](https://github.com/claasahl/MOSIS/blob/develop/src/main/java/de/claas/mosis/processing/debug/Time.java).

### Related Design Problems:
* [[Which functionality must a module provide?|structure-and-design-of-modules#which-functionality-must-a-module-provide]]
* [[Can a module's functionality be dynamically extended?|structure-and-design-of-modules#can-a-modules-functionality-be-dynamically-extended]]


## Data Sources and Sinks
Support for new data formats, data retrieval and data storage mechanisms can be added to the framework. The framework supports a set of commonly utilized data formats and the like. However, further proprietary data formats or domain-specific data storage places can be added.

The _StreamHandler_ and _StreamHandlerImpl_ interface can be utilized for these purposes. The _StreamHandler_ class is meant to enable developers to realize custom data formats. Overwriting the _process_ method and accessing the raw data via _getInputStream_ and _getOutputStream_ methods allows this. On the other hand, the _StreamHandlerImpl_ class allows developers to implement new data retrieval and data storage mechanisms. Here, the _getInputStream_ and _getOutputStream_ methods need to be implemented in this case. They can be utilized to provide access to information on a website, in files and the like.

In cases where no streaming is involved, the _DataHandler_ class can be utilized as a template. Here, the _process_ method is implemented to read data from some data source (i.e. other than an input stream; e.g. a queue or list) or write to a data sink (i.e. other than an output stream).

An example for implementing raw access to a file is shown [here](https://github.com/claasahl/MOSIS/blob/develop/src/main/java/de/claas/mosis/io/FileImpl.java). The realization is done by implementing the _StreamHandlerImpl_ interface. Another example is listed [here](https://github.com/claasahl/MOSIS/blob/develop/src/main/java/de/claas/mosis/io/QueueHandler.java) where the _DataHandler_ class is extended to utilize a queue.

### Related Design Problems:
* [[Can data format and kind of stream vary independently?|Data-Sources-and-Sinks#can-data-format-and-kind-of-stream-vary-independently]]
* [[Where does data come from and go to?|Data-Sources-and-Sinks#where-does-data-come-from-and-go-to]]


## Links
Links represent directional connections between pairs of modules, thus modelling the flow of information from one module to the next.

It is their purpose to accept data from one module and provide it to another module when requested. However, there are situations in which certain data must not be transferred from one module to the next. This might be case when a module produces multiple kinds of output values (i.e. numbers and strings) while an adjacent module can only handle numeric values. Here, a link could take the responsibility of filtering out unwanted types of values. Of course an alternative approach would be to implement this sort of filtering in a separate module (see ``[Adding Modules](#adding-modules)''). However, a mechanism that transports data is required nonetheless (i.e. it cannot not be done by modules alone). Thus, it does not really matter and the decision is left to the developer's preferences.

Even though several common types of links are already implemented in the framework, there may be the need to add new ones in the future, which cover special use-cases. If such a need arises then the implementation is most easily done by extending the _LinkAdapter_ class or any other concrete _Link_ implementation. Of course, it is sufficient to implement the _Link_ interface but this requires more effort. In almost all cases, it will suffice to specialize either _push_ or _poll_ method.

This would be the case if the _Link_ is supposed to perform more than simple data validation. Thus requiring the developer to implement _push_ and / or _poll_ method. They are utilized by the framework to push any given output values / data from a module into an intermediate buffer and to poll this data from the buffer.

An example for implementing the _push_ method is shown [here](https://github.com/claasahl/MOSIS/blob/develop/src/main/java/de/claas/mosis/flow/BiasedLink.java). It demonstrates the case where one would want to filter the flow of data between two modules, then this is most easily done by extending the _LinkAdapter_ class and specializing the _push_ behavior.

### Related Design Problems:
* [[How does information travel in-between modules / nodes?|Flow-In-Between-Modules#how-does-information-travel-in-between-modules--nodes]]
* [[How can modules be configured / parametrized?|structure-and-design-of-modules#how-can-modules-be-configured--parametrized]]


## Functions Across the Entire Graph
From time to time, it may be beneficial to add an analysis mechanism or function that operates on a graph of modules. Examples of this functionality range from simply saving the graph to a file, determining leaf and root nodes to ensure that all modules are potentially reachable (i.e. they can potentially be fed with data). The framework provides the means to realize such functionalities via the _Visitor_ interface.

The general idea is that an _Iterator_ is utilized (by the framework) to visit all nodes within a graph in an orderly fashion. For each type of node, the _Visitor_ interface provides a corresponding method (e.g. _visitPlainNode_ and _visitCompositeNode_). Both of which can be freely implemented. When visiting a node, a method that corresponds to the type of node (i.e. _PlainNode_ and _CompositeNode_), is called on the _Visitor_ interface. Functions of this sort may have certain assumptions on the ordering of modules. Thus one should consider available _Iterator_ implementations and check whether they already fulfil the requirements. If not, it may be necessary to implement a corresponding _Iterator_ as well.

For example if one wanted to initialize all modules within a graph, this functionality is easily created by implementing the _Visitor_ interface. The [example](https://github.com/claasahl/MOSIS/blob/develop/src/main/java/de/claas/mosis/flow/visitor/SettingUpVisitor.java) shows a _Visitor_ that visits all modules exactly once and calls there _setUp_ method.

### Related Design Problems:
* [[How are functions across the (entire) graph implemented (i.e. processing of data or serialization of graph)?|Flow-In-Between-Modules#how-are-functions-across-the-entire-graph-implemented-ie-processing-of-data-or-serialization-of-graph]]
* [[How can contents of compositions be accessed sequentially?|Flow-In-Between-Modules#how-can-contents-of-compositions-be-accessed-sequentially]]


## Alternative Traversal Methods
Considering the various analysis techniques and endless possibilities of transformations of a module-graph, it becomes apparent that certain techniques require certain traversal methods. Thus, a specific traversal method is usually dependent on the kind of function that is to be performed on the graph. Of course, the same applies the other way around. Functions will likely produce different results depending on the chosen traversal method. Whenever another analysis technique or function is added to the framework, it may be required to add a new traversal method as well. This can be most easily done by implementing the _Iterator_ interface or by sub-classing an existing _Iterator_ implementation.

The main methods of this interface are _hasNext_ and _next_. They are utilized to tell the framework that there are still more items which can be traversed (i.e. _hasNext_ method) and provides the means to access these items in a sequential fashion (i.e. _next_ method).

An example of an _Iterator_ implementation is shown [here](https://github.com/claasahl/MOSIS/blob/develop/src/main/java/de/claas/mosis/flow/iterator/OneShotLevelOrder.java). The shown example provides sequential access to a graph of modules in such a way that the items are returned with respect to their depth within the graph (i.e. shortest distance from a root). It is a level ordered _Iterator_.

### Related Design Problems:
* [[How can contents of compositions be accessed sequentially?|Flow-In-Between-Modules#how-can-contents-of-compositions-be-accessed-sequentially]]
* [[How are functions across the (entire) graph implemented (i.e. processing of data or serialization of graph)?|Flow-In-Between-Modules#how-are-functions-across-the-entire-graph-implemented-ie-processing-of-data-or-serialization-of-graph]]
	