Definition: Deals with instantiation of objects

• Singleton
    *  used when we must ensure that only one instance of a class is created and when the instance must be available through all the code.
    * Common usage: Logger classes, configuration classes, accessing resource in shared mode, other design patterns implemented as singletons: factories and abstract factories, builder and prototype.

• Factory
   * creates object without exposing the instantiation logic to the client
   * framework delegate the creation of objects derived from a common superclass to the factory.

• Factory Method
   * defines an interface for creating objects, but let subclass to decide which class to instantiate
   * refers to the newly created object through a common interface

• Abstract Factory
   * Offers the interface for creating a family of related object without specifying their classes.

• Builder 
  * Defines an instance for creating an object but letting subclasses decide which class to instantiate
  * allows a finer control over construction

• Prototype 
  * Create new objects by copying 

• Object Pool
  * Reuses and shares objects
  * use when there are several clients that needs the same stateless resource which is expensive to create
  * common usage: Database connections, remote objects


Reference:
 https://www.google.com/amp/s/www.oodesign.com/amp/