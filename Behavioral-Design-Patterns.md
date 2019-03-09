## Purpose: deals with responsibilities and communication between objects.

### Chain of Responsibility
- avoids attaching the sender of a request to its receiver
- objects become parts of a chaining and the request is send from one object to another across one of the objects will handle it
- used when more than one object can handle a command
- handler is not known in advance
- handler should be determined automatically

### Command
- encapsulates a request in an object
- allows the parameterization of clients with different request
- allows saving the request in a queue

### Interpreter
- Map a domain to a language, the language to a grammar, and the grammar to a hierarchical object- oriented design.

### Iterator
- Provide a way to access the elements of an aggregate object sequentially without exposing its underlying representation.
- access contents of a collection without exposing its internal structure.
- support multiple simultaneous traversal of a collection.
- provide a uniform interface for traversing different collection.

### Interpreter
- Map a domain to a language, the language to a grammar, and the grammar to a hierarchical object- oriented design.

### Iterator
- Provide a way to access the elements of an aggregate object sequentially without exposing its underlying representation.
- access contents of a collection without exposing its internal structure.
- support multiple simultaneous traversal of a collection.
- provide a uniform interface for traversing different collection.

### Mediator
- Define an object that encapsulated how a set of objects interact.
- promotes loose coupling by keeping object from referring to each other explicitly
-  use when : 
    * a set of objects communicate in a well- defined but complex ways. 
    * reusing an object is difficult because it refers to and communicate with many other objects.
    * a behavior that's distributed between several classes should be customization without a lot of sub classing.

### Observer
- Define a one- to- many dependency between objects so that when one object changes state, all its dependents are notified and updated automatically.
- Used when state in one object must be reflected in another object without keeping it tightly coupled.
- Samples: MVC and Event Management

### Strategy 
- Define a family of algorithms encapsulate each one and make them interchangeable.
- let algorithm vary independently from clients

### Template Method
- Define a skeleton of an algorithm in an operation
- lets subclasses redefine certain steps of an algorithm without changing the algorithm structure.
- should be used to implement invariant parts of an algorithm once and leave it up to subclasses to implements
- refactoring is performed and common behavior is identified

### Visitor
- Represents an operation to be performed on the element of an object
- Let you define a new operation without changing the classes of the element on which it operates

### Null Object
- provides intelligent do nothing behavior
- used to avoid special if blocks for do nothing code

References:

• https://www.oodesign.com

• https://www.tutorialspoint.com/design_pattern
