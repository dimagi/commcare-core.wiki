The CommCare code base uses a hand-rolled object serialization framework to ensure compatibility with J2ME (we've since updated to Java 7). This serialization framework has a few details and gotchas that developers need to keep in mind.

Object serialization is a way to persist objects across executions of a program by turning a (Java) object into a series of bytes that can be stored and used to reconstitute the object later.

## How it works

### The ProtocolFactory class
The `ProtocolFactory` class is responsible for keeping track of all the serializable classes, creating new instances of those classes for deserialization, and mapping classes to a unique hash used for knowing which class to inflate. At the Android level serializable classes (those that implement `Externalizable`) are gathered at startup by analyzing the dex file and are then registered with the `ProtocolFactory` instance. Tests and the CLI use the `LiveProtocolFactory`, which lazily registers serializable classes at serialization time, hence only allowing for classes to be deserialized if they have been serialized during program execution once before. 

### the Externalizable interface


### Different serialization methods

 * nullable
 * poly list
 * empty if null


## When do class modifications requires data migrations?