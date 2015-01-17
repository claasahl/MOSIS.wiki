## Structure and Design of Modules 
Here the structure and overall design aspects of modules are discussed. This design problem influences large parts of the framework and must be cautiously considered. With respect to the requirements (see \refs{rq}), the following points shall be touched upon in the course of this section.

- **Reusability:** The modules of the framework are intended to perform tasks (i.e. reading data from a file, computing moving average, classifying data samples, etc.) such that each module can be utilized multiple times. Configuration of modules should also be constructed in a way that allows reusability.
- **Extensibility:** Adding further modules to the framework must be easily possible (e.g. new data sources, artificial intelligence algorithms, etc.). Usability of the framework needs to be weighted against the ease of adding new modules.
- **Iterative:** The modules of the framework must be designed such that they are capable of handling large amounts of data. Their structure should not limit the amount of throughput, but rather enable utilization of arbitrarily large datasets (i.e. starting with several thousands of data samples and going to potentially infinite datasets).
- **Scalability:** Similarly to the above requirement, the modules should not only be able to handle infinite data streams, but the framework should also cope with large amounts of utilized modules (i.e. several hundred modules).


### Which functionality must a module provide?
The concept of reusable modules is important. Their proper design is crucial to the usability of the framework. It must be clear which responsibilities and functions are taken care of by these modules. Each module shall perform a single task only. The idea is that a single task per module increases reusability, while too abstract and complex tasks or very specialized tasks in a module are likely to decrease reusability. Here, the strategy design pattern is utilized. It defines a simple interface that allows the framework to pass data into modules and retrieve data from them. This has the benefit that clients can simply utilize the given interface for any module. Thus allowing them to use different modules interchangeably. On the other hand, a naive implementation would likely require a client to tightly couple with utilized modules. Thus making maintenance and reusability difficult or even impossible.

The strategy design pattern is an object-based behavioral design pattern that allows the flexibility of choosing any algorithm from a family of algorithms at run-time. The following paragraphs are based on the description of the strategy design pattern as shown in \cite[p. 349]{design_patterns}.

**Structure:** The structure of the strategy design pattern is illustrated in \reff{strategy-structure}.  Its general idea is to provide an algorithm's interface and create a whole family of algorithms by sub-classing / implementing this very same interface.

**Participants:** The strategy design pattern has three participants, which are described hereafter.
- **Strategy:** Represents the main class of this design pattern. It defines an interface that all algorithms in a given family have in common. The _Client_ object references a _Strategy_ instance and utilizes it to call the algorithm defined by it.
- **ConcreteStrategy classes:** Each of them represents a concrete strategy / algorithm within the family. These are the concrete implementations of the _Strategy_ interface. At run-time any of them can be chosen.
- **Client:** This is utilized to call _Strategy_ classes. It references a _Strategy_ instance and may take care of its initialization.

\devfigure{strategy}{Illustrates the structure of the strategy design pattern as defined by \cite[p. 349]{design_patterns}. The relationship among _ConcreteStrategy_ classes and abstract _Strategy_ is highlighted.}{Shows the implementation of the strategy design pattern. Here the _Processor_ interface and a few exemplary implementations are highlighted.}

**Collaborations:** Developers are meant to avoid working with _ConcreteStrategy_ classes directly in order to avoid tight coupling. The _Context_ and _Strategy_ classes work together. The _Context_ object provides all necessary information to a _Strategy_ object and requests to _Strategy_ implementations are usually forwarded by the _Context_ object as well. In most cases, a client will collaborate with the _Context_ object (e.g. instructing it to use a particular strategy) rather than interacting with it directly.

**Implementation:** An implementation of the strategy design pattern is shown in \reff{strategy-impl}. No major adjustments of the design pattern were required for the realization in this context.

The _Processor_ class defines a simple interface with three methods which also closely resemble the module's life circle and represents the _Strategy_ interface. The _Strategy_ interface is represented by this very same interface. Its method accepts input values as well as a list for output values. It is the idea that the framework passes a set of input values in (i.e. first parameter) and a second set of values is interpreted as output data by the method (i.e. second parameter). Concrete implementations of the _Processor_ interface are meant to read the input data (if appropriate) and provide some output values. However, utilization of the input data or output data is optional. A module does not have to provide output data nor does input data have to be interpreted. In any case, it should be kept in mind that altering the input data can affect other modules as well (e.g. changing order in list or manipulating single entries).

Furthermore, the methods _setUp_ and _dismantle_ are part of the interface. They are called by the framework to initialize and to finalize a module. The _setUp_ method is called by the framework before the _process_ method is called for the first time. It is intended to allow developers to perform any configurations, preparations and so on. The _dismantle_ method is called by the framework when the module is no longer needed and its allocated resources can be freed.

\defaultfigure[\diagramwidth]{F/life-circle}{Shows the life circle of a module within the framework.}{fig:life-circle}

The overall life circle of a module is illustrated in \reff{life-circle}. There it also becomes obvious that the _setUp_ and _dismantle_ methods may be called more than once within the life time of a module.


### How can modules be configured / parametrized?
As described earlier, each module is intended to perform a single task only. However, it is not the author's intention to create a gigantic pool of modules in which each module performs a very specialized task (e.g. calculate average of last five data points, low pass filter with a cut-off frequency at 100 Hz, etc.). Instead modules shall perform tasks with a feasible and sensible layer of abstraction (e.g. calculate moving average of last $n \in \mathbb{N}^{+}$ data points, low pass filter with a frequency of $m \in \mathbb{R}^{+}$ Hz, etc.). Thus, a reasonable level of configuration is desirable. It keeps the number of modules from exploding while still enabling reusability (even fostering it).

A naive realization of such functionality could implement configurable parameters in each module individually (e.g. _getFrequency_ and _setFrequency_ in case of the low pass filter). However, this approach would enforce a tight coupling between modules and clients using them. Thus clients would no longer be able to utilize the _Processor_ interface to its full degree. Instead, they have to remember the interface for each module separately. For these reasons the strategy design pattern is utilized. A common interface for configuration of parameters is defined. Thus reducing the coupling between modules and clients, as they can again utilize the _Processor_ interface.

**Design Pattern:** The structure and their corresponding participants of the strategy design pattern have been described earlier in this chapter. For more details on the strategy design pattern refer to [[Which functionality must a module provide?|structure-and-design-of-modules#which-functionality-must-a-module-provide]].

**Implementation:** \reff{strategy-impl-configurable} highlights the implementation of the strategy design pattern in this context. There was no need for major adjustments.

\defaultfigure[\diagramwidth]{F/strategy-impl-configurable}{Shows the implementation of the strategy design pattern in the context of configurability. The classes _ConfigurableAdapter_ and _Configurable_ are shown.}{fig:strategy-impl-configurable}

The _Strategy_ interface is represented by the _Configurable_ class. The _Configurable_ interface contains three methods for retrieving and manipulating parameters. The interface can then be implemented in various ways and may be reused throughout the framework. It can be utilized to retrieve all available configuration parameters (i.e. _getParameters_ method), to retrieve actual configuration parameter values (i.e. _getParameter_ returns the corresponding value given a parameter name) and manipulate configuration parameter values (i.e. _setParameter_ sets the corresponding value that is associated with a parameter name).

The reason of this interface is that there are multiple places in the framework where such configuration options are useful. They are shown in [[Which functionality must a module provide?|structure-and-design-of-modules#which-functionality-must-a-module-provide]], [[How does information travel in-between modules / nodes?|Flow-In-Between-Modules#how-does-information-travel-in-between-modules--nodes]] and [[Can data format and kind of stream vary independently?|Data-Sources-and-Sinks#can-data-format-and-kind-of-stream-vary-independently]]. If it was not for them, the _Configurable_ and _Processor_ interfaces could be merged into a single interface.


### How can parameters be constrained / conditioned? 
With the introduction of configuration parameters, it also becomes necessary to constrain them. This may not be required in all cases but certainly many configuration parameters will need some type of constraint in order to alert about invalid configuration options (i.e. only positive numbers, only integers, only a set of values, etc.).

In order to allow a large diversity of such constraints and reduced coupling. The strategy design pattern is used once more.

**Design Pattern:** For more information on the strategy design pattern refer to [[Which functionality must a module provide?|structure-and-design-of-modules#which-functionality-must-a-module-provide]]. There, its structure and participants are described in more detail. The pattern itself is an object-based behavioral design pattern that allows interchangeability of components within a family of algorithms at run-time.

**Implementation:** \reff{strategy-impl-condition} shows the structure and implementation of the strategy design pattern in this context. Again, no major adjustments were required.

\defaultfigure[\diagramwidth]{F/strategy-impl-condition}{Shows the implementation of the strategy design pattern for constraining configuration parameters. The _Condition_ interface and several concrete implementations are highlighted.}{fig:strategy-impl-condition}

The _Strategy_ class is represented by the _Condition_ interface. The _Condition_ interface contains a single method for determining the compliance of a value with a given configuration parameter. The method _complies_ is utilized by the framework to ensure that all configuration parameters have valid values. Here, it can be safely assumed that the configuration parameter will always have a non-empty value (i.e. non-null). The idea is that this method is called right before a configuration parameter would be changed. Depending on the result of this method, the new configuration value is either accepted or rejected.


### How are dependencies and relations between parameters expressed?
With increasingly capable modules, it is likely that there is the need to express relations among configuration parameters. This can be helpful to automatically convert between a set of different units (e.g. \celsius{} and \farenheit{}, seconds and date, etc.), but it can also the used to further constraint configuration parameters based on another parameter's value. In short, it synchronizes configuration parameters within a module as long as a relation among them has been (explicitly) defined. Again, the strategy is utilized to realize this functionality in a way that allows great diversity and does not require a tight coupling. 

**Design Pattern:** For more information on the strategy design pattern refer to [[Which functionality must a module provide?|structure-and-design-of-modules#which-functionality-must-a-module-provide]]. Details on the structure and participants can be reviewed there. This design pattern enables interchangeability of components within a family of algorithms at run-time and belongs to the category of object-based behavioral design patterns.

**Implementation:** The realization of this design pattern is shown in \reff{strategy-impl-relation}. No major adjustments were required.

\defaultfigure[\diagramwidth]{F/strategy-impl-relation}{Shows the implementation of the strategy design pattern  for synchronizing and constraining parameters as well as tracking their changes. The _Relation_ interface and several of its sub-classes are highlighted.}{fig:strategy-impl-relation}

The _Strategy_ class is represented by the _Relation_ interface. The _Relation_ interface requires a single method to be implemented. The _compute_ method takes the actual _Configurable_ component as well as the configuration parameter being manipulated and its new value. It can be safely assumed that the _Configurable_ object and configuration parameter will always have a non-empty value (i.e. non-null). This method is called to approve changes in configuration parameters in relation to other parameters and also to keep multiple of such parameters synchronized and keep track of their changes. Internally concrete implementations of the _Relation_ interface will make sure to adjust other configuration parameters according to a (proposed) change.


### How do these objects (i.e. Configurable, Relation, Condition) work together?
The last few statements were concerned with various aspects of configuration. Here the interaction between those parts of the framework is discussed. It is one thing to provide constraints and express relations among configuration parameters, but it is a very different thing when and where they come into play. The general idea is to provide a default implementation that combines all these aspects.

This can be realized with the adapter design pattern. It allows to combine several interfaces while still adhering the _Configurable_ interface. Another benefit is that it can be reused as often as required. On the other hand, a naive approach would likely result in code redundancies as the same functionality would be implemented in different parts of the framework (e.g. individual modules would utilize the _Condition_ interface separately).

The adapter design pattern is an object-based structural design pattern. It allows multiple otherwise incompatible interfaces to work together and adapts them to an interface that a client expects. The following paragraphs are based on Gamma et al.'s view of this design pattern \cite[p. 157]{design_patterns}.

Alternatively, this could also have been realized with the facade design pattern \cite[p. 208]{design_patterns}. However, the result would have been the same (or at least very similar). Due to the simple nature of the would-have-been sub-system, it was decided to utilize the adapter design pattern instead. Latter can also be easier illustrated in a way that is consistent with other figures in this chapter.

**Structure:** \reff{adapter-structure} shows the adapter design pattern. The overall idea is to adapt an interface to an expected interface and thus allowing otherwise incompatible interfaces to work together.

**Participants:** The four participants of the adapter design pattern are described hereafter.
- **SomeClass:** This class defines an interface that is intended to be used by clients.
- **Client:** Uses classes of the above type.
- **AdaptedClass:** This class defines an interface to be utilized by clients. It can also be a set of classes, which should be used by clients.
- **Adapter:** This is the main class of the design pattern. It makes _SomeClass_ and _AdapatedClass_ compatible.

\devfigure{adapter}{Illustrates the structure of the adapter design pattern as defined by \cite[p. 157]{design_patterns}.}{Shows the implementation of the adapter design pattern as part of the framework. Here, the interaction between various configuration related parts of the framework (i.e. _Configuration_, _Condition_ and _Relation_) is highlighted.}

**Collaborations:** Clients utilize _Adapter_ objects in the same way they would treat _SomeClass_ objects. The only difference is that _Adapter_ objects call operations on the _AdaptedClass_ class in order to complete requests from clients.

**Implementation:** The implementation of the adapter design pattern can be reviewed in \reff{adapter-impl}. There were no major adjustments necessary.

The _Adapter_ class is represented by the _ConfigurableAdapter_ and the _AdaptedClass_ class is represented by both _Condition_ and _Relation_ interfaces. The _Configurable_ class represents _SomeClass_.

The _ConfigurableAdapter_ class acts a _Configurable_ class, but also allows constraints and relations among configuration parameters. To clients the extra functionality is completely transparent. Only those parts of the framework that need to know about this extra functionality have the ability to manipulate constraints and relations. All other parts will simply be informed if a constraint was not met. Internally, the _ConfigurableAdapter_ class queries all related _Condition_ implementations right before a configuration parameter would be changed. Only if all conditions for a given parameter accept this change, only then all _Relation_ objects are queried and the actual change is performed. Otherwise, the change would be rejected. As for the relations, they are evaluated after a change has occurred.


### How can typed parameters (i.e. not just strings) be supported?
The configuration of modules and links (see [[Design Problems|Design-Problems]]) are coined towards utilization of strings to enhance portability of the framework (to different programming languages and operating systems). However, it is likely to become frustratingly cumbersome to convert non-string parameters back and forth all the time. To ease this burden, the framework employs the template design pattern in order to provide access to parameters in the form of primitive data types. This enables the change of parameters without the hassle of converting them manually.

The template design pattern offers access to parameters in the form of primitive data types (i.e. integer, boolean, floating point numbers, etc.). However, it internally only utilizes the original string-based interface. In doing so the template takes care of the conversion to and from strings, whereas a naive implementation would likely store these parameters of different types separately. Thus affecting portability of the framework as it increases the framework's dependency of the chosen programming language and in some cases the operating system in use as well (i.e. at the very least it makes it more difficult and complex to port).

The following paragraphs are based on the definition of the template design pattern by Gamma et al. \cite[p. 360]{design_patterns}. It is an object-based behavioral pattern, which defines a skeleton of an algorithm or general functionality and defers steps of it to sub-classes. This enables sub-classes to adapt the algorithm to their need without changing the algorithm's overall structure.

**Structure:** The structure of the template pattern is illustrated in \reff{template-structure}. Its general idea is to provide a unified structure for an algorithm and defer certain parts of that algorithm to sub-classes.

**Participants:** The template design pattern has two participants, which are described hereafter.
- **AbstractClass:** This is the main class of the design pattern. It defines the overall structure of an algorithm and as well as those steps that are subject to variations. The actual template methods then utilize this structure.
- **ConcreteClass classes:** These classes represent variations of the original algorithm, but do not change its structure. Here only variations of the original algorithm are implemented.

\devfigure{template}{Illustrates the structure of the template design pattern as defined by \cite[p. 360]{design_patterns}. The _AbstractClass_ defines a set of template methods as well as a set of function-specific / algorithm-specific operations. _ConcreteClass_ classes are meant to change the behavior of these operations. The template methods are typically based on these operations as well.}{Shows the implementation of the template design pattern. _ConfigurableAdapter_ contains both function-specific methods (i.e. _getParameter_, _setParameter_ and _getParameters_) and template methods (e.g. _getBoolean_, _setBoolean_, etc.).}

**Collaborations:** The _AbstractClass_ class is an interface that defines a method for each step, in which an algorithm is subject to change. It then utilizes these methods in its template methods. The actual realization and / or specialization of the algorithm's steps is left to _ConcreteClass_ classes.

**Implementation:** The actual implementation of the template design pattern can be reviewed in \reff{template-impl}. The naming and structure of the interfaces have been adapted to reflect the context, in which they are used, more accurately.

Here the _AbstractClass_ class is represented by the class _ConfigurableAdapter_. This class provides three primitive methods that are subject to variations and defines several template methods that utilize them. The actual primitive methods correspond to the interface defined by _Configurable_ (see [[How can modules be configured / parametrized?|structure-and-design-of-modules#how-can-modules-be-configured--parametrized]]). All template methods direct their calls towards these methods, thus allowing to store and to retrieve configuration parameters of numerous data types (i.e. boolean, integer, etc.).

e.g. storing and retrieving of configuration parameters as a boolean value is realized in templates methods _getBoolean_ and _setBoolean_. Both of these methods utilize the _Configurable_ interface internally. Thus, they also take care of any necessary conversions between string values and their boolean representations.

One of the most obvious differences is the absence of any concrete sub-classes. This is due to the fact that _ConfigurableAdapter_ already provides a default implementation for each primitive method. Nonetheless, it can be sub-classed and the desired parts can be overwritten.


### Can a module's functionality be dynamically extended?
Especially during development, it can be useful to dynamically extend a module’s responsibilities. This can be leveraged to generate statistics such as processing time that a module requires to compute output values, determining the actual sampling frequency at a given module and many more. Other applications could ensure that parameters of a module are read-only or that certain parameters are ignored.

A naive implementation could realize such suggestions by directly sub-classing a given module and manipulating it in a way that it meets their requirements. However, this approach is quite cumbersome and has several drawbacks. It completely neglects the fact that all of the suggestions above can be realized independently of a concrete module. Any module could be utilized subject to a statistical analysis, but sub-classing all modules to include extra functionalities is neither feasible nor a practical approach. Further drawbacks are code redundancies, increased chance of errors as well as minimal reusability. Instead the decorator design pattern could be utilized.  It allows to dynamically wrap any given module (i.e. without the need to sub-class it) and easily allows a module to be extended with several new responsibilities, which would not have been easily possible with the naive approach.

The decorator design pattern is an object-based structural pattern. It allows a class to extend its responsibilities in a dynamic way without sub-classing it. An elaborated review of this design pattern can be found in \cite[p. 196]{design_patterns}.

**Structure:** The structure of the decorator pattern is illustrated in \reff{decorator-structure}. By referencing a given module, the decorator can wrap it and extend its responsibilities. Therefore developers can still use the component's interface and treat decorated objects in the same way they would treat regular modules (i.e. without having to make a distinction between them).

**Participants:** The decorator design pattern has four participants, which are described hereafter.
- **Component:** Represents the main class of an object-structure. Furthermore, the class declares operations that are common to all components and it provides default implementations where appropriate.
- **ConcreteComponent classes:** They are concrete realizations of the _Component_ interface. One or more of these implementations are meant to be extended in terms of functionality and responsibility.
- **Decorator:** Is the main class of the decorator design pattern. It defines the same interface as a regular _Component_, but manages a reference to an arbitrary component and wraps all interface calls to it. Thus, the decorated component can only be indirectly accessed. All queries and calls have to go through the _Decorator_ object.
- **ConcreteDecorator classes:** They extend the _Decorator_ class and add any desired functionality to it.

\devfigure{decorator}{Illustrates the structure of the decorator design pattern as defined by \cite[p. 196]{design_patterns}. The generic _Component_ interface is shown as well as the _Decorator_ classes. Their relationship is highlighted.}{Shows the implementation of the decorator design pattern in the framework. Several variations of the _Decorator_ class are shown.}

**Collaborations:** The _Decorator_ class forwards  / wraps any call to the referenced _Component_ object and optionally executes additional operations before and after doing so.

**Implementation:** An implementation of the decorator design pattern is shown in \reff{decorator-impl}. No adjustments of the pattern were required.

The _Component_ class is represented by the _Processor_ interface, while the design pattern's main participant _Decorator_ is represented by _DecoratorProcessor_. The default implementation of the _DecoratorProcessor_ references a single _Processor_ instance and wraps every method call to it. When sub-classing _DecoratorProcessor_, the desired functionality can be realized by overwriting one or more methods.
