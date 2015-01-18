This section discusses matters related to the third design problem (i.e. data sources and sinks). Several related requirements (see \refs{rq}) are picked-up in the course of this section. The most involved ones are highlighted hereafter.

* **Stream-based**: This part of the framework must be designed in such a way that it enables a stream-based processing of data samples. The reading and writing mechanisms should work with a single data sample at a time.
* **Scalability**: These mechanisms must also be able to handle varying sizes of datasets. Smaller datasets (i.e. less than $10^4$ data samples) as well as large datasets (i.e. greater than $10^6$ data samples) should be supported.
* **Reusability**: The components in this part of the framework should be designed to be reusable. The interfaces and classes for accessing data should be utilized multiple times.
* **Extensibility**: It should be easy to add support for further data formats as well as data storage places.
* **Support for distribution**: The components should be designed to enable inter-process and inter-machine communications. There should be the option to utilize network-based communication protocols.

### Where does data come from and go to? 
The whole framework would not make much sense without an easy possibility to utilize existing data data sources (i.e. files, network, etc.). Thus, the framework provides the means to read and write arbitrary data. It should enable developers to access available data files, network-based data sources and so on. However, there should be no tight coupling between the framework and its data sources or data sinks. Instead, they should be an integral part of it (i.e. they should be a regular module). This way data sources and sinks can be treated uniformly with any other module in the framework. In order to accomplish this, the strategy design pattern is employed to avoid unnecessary redundancies in the source code.

**Design Pattern:** The strategy design pattern has been discussed previously. Refer to [[Which functionality must a module provide?|structure-and-design-of-modules#which-functionality-must-a-module-provide]] for more details on its structure, participants and so on.

**Implementation:** \reff{strategy-impl-data-handler} shows the strategy design pattern and the way it is implemented in the framework. There were no noteworthy adjustments required.

\defaultfigure[\diagramwidth]{F/strategy-impl-data-handler}{Shows the implementation of the strategy design pattern for reading and writing arbitrary data.}{fig:strategy-impl-data-handler}

The _Strategy_ class is represented by the _DataHandler_ class. It resembles a typical module, but already provides commonly utilized configuration parameters. These can be used to make the _DataHandler_ read-only, write-only as well as readable and writable. Additionally, it provides a minimal basis for those modules that want to read / write data.

It should be noted that this _DataHandler_ class merely provides an abstract and very basic view on the topic in question. In most cases, an existing implementation of the interface might be more preferable than starting from scratch. In particular, refer to [[Can data format and kind of stream vary independently?|Data-Sources-and-Sinks#can-data-format-and-kind-of-stream-vary-independently]] if stream-based resources (i.e. files, network, etc.) are involved.


### Can data format and kind of stream vary independently?
The data that is being processed in the framework may stem from a variety of places and may be present in even more data formats. Naturally, the framework supports a set of commonly employed data formats (e.g. CSV, ARFF, JSON, etc.) as well as numerous data storage places (e.g. files, HTTP, FTP, etc.). A naive implementation would create a module for each combination of data format and place of origin. Only these few examples already add up to nine combinations (i.e. CSV+file, CSV+HTTP, CSV+FTP, ARFF+file, ARFF+HTTP, etc.). If compression variants are included (e.g. zip and tar) then this number grows even larger (i.e. 27 different combinations). It is obvious that such a number of combinations cannot be easily maintained if implemented in individual modules. It should also be mentioned that this number is very likely to increase even more as data formats and places grow. Especially, for the latter two reasons the manual and naive way cannot be recommended.

It is desirable to vary data formats and data storage places independently, such that the number of components becomes manageable. In principle data formats are not bound to the way they are stored (i.e. in file, database or network). Ideally, each data format should be usable with any data storage mechanism. This would drastically reduce code redundancies and increase reusability. At run-time the seeked combination and place could be created dynamically. It should also be possible to add a new format without changing any data storage or data retrieval mechanism. The same goes the other way around. All of these expectations can be met with the bridge design pattern.

The bridge design pattern represents an object-based structural design pattern. The general idea is to decouple an abstraction from its implementation and thus allowing them to vary independently. This pattern can be reviewed in \cite[p. 171]{design_patterns}.

**Structure:** The structure of the bridge pattern is illustrated in \reff{bridge-structure}. The overall structure separates an abstraction from its implementation into two objects, which can vary independently of each other.

**Participants:** The bridge design pattern has four participants, which are highlighted hereafter.
* Abstraction: Is one of the two main classes in this design pattern. This class represents an abstraction which references an _Implementation_ instance. The interface of this class resembles that of the _Implementation_ class but usually contains a few more methods. Whenever appropriate the referenced implementation is called.
* SpecializedAbstraction classes: These classes are specializations of the _Abstraction_ class. They typically specialize one of the additional methods that the _Abstraction_ class provides.
* Implementation: This is the second main class in the design pattern. It defines an interface for the implementation. This interface, however, is typically somewhat resembled in the _Abstraction_ class.
* ConcreteImplementation classes: These classes extend and / or implement the _Implementation_ class.

\devfigure{bridge}{Illustrates the structure of the bridge design pattern as defined by \cite[p. 171]{design_patterns}.}{Shows the implementation of the bridge design pattern.}

**Collaborations:** The _Abstraction_ class references an instance of the _Implementation_ class. The _Implementation_ does not know anything about the _Abstraction_. Where appropriate the _Abstraction_ calls the _Implementation_ that it references.

**Implementation:** The implementation of the bridge design pattern is shown in \reff{bridge-impl}. Apart from name changes, no adjustments of the design pattern were required.

The _Abstraction_ and _Implementation_ classes are represented by _StreamHandler_ and _StreamHandlerImpl_ respectively. On the one hand, the _StreamHandler_ takes care of parsing and / or generating a particular data format (e.g. XML, JSON, etc.). On the other hand, the _StreamHandlerImpl_ defines an interface for accessing some raw data through a stream (e.g. file, web, etc.). This _StreamHandlerImpl_ is referenced by _StreamHandler_ and called when data is to be read from somewhere or saved somewhere.

The _StreamHandler_ defines two methods for accessing raw data. The operations _getInputStream_ and _getOutputStream_ are meant to provide access to a stream-based resource every time they are called. Respectively, _getInputStream_ provides read access while _getOutputStream_ provides write access to the same resource. Depending on the concrete implementation of _StreamHandlerImpl_ the utilized resource will change (i.e. whether it is a file on the local computer or somewhere on the network). As for the _StreamHandler_ class, it references a concrete implementation of _StreamHandlerImpl_ and defines three methods. It also contains methods _getInputStream_ and _getOutputStream_ which utilize the methods on the _StreamHandlerImpl_ interface. However, the actual streams are buffered to refrain from opening unnecessarily many streams. Specialized abstractions, such as _Serialization_ or _AbstractTextFormat_, utilize these methods during parsing (i.e. _process_ method). Here input and output streams are utilized to read or write a particular data format.