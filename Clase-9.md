**Structural Patterns**

* Learned that design patterns are good practices of how to structure software at the class level
* Before design starts, software architects define the architecture of the system
* Architecture involves defining the components of the system, components are the pieces of the system
* The architecture is at a higher level than the design. So design patterns are not considered in this phase
* Analogous to the design patterns, there are architectural patterns


Model View Controller
* MVC is one of the most common architectural patterns for implementing user interfaces
* Standard web devolpment
* Divides the system in three separated parts

Controller
* Sends commands to the model to update the models state it can also send commands update the representation of the model.
* Contains the main logic of the application and the flow of the user interaction

Model
* Stores data that is retrieved to the controller and displayed in the view. 
* When a change in the data occurs, the controller updates the model
* Model usually represents the database tables or any other source of persistent data 

View
* Request information from the model that it uses to generate an output representation to the user
* For example a view in a web application is an HTML file that the user interacts with.



**Abstract Data Type**

**ADTS ARE NOT AN OBJECT ORIENTED CONCEPT**

* Key concept to understand data structures
* Set of objects together with a set of operations
* Data types are integers, binary, doubles
* ADT types are Lists, Queues, Sets, Graphs
* Like any other data type ADTs have operations associated > Add, remove, contains

How can we implement ADT in Java
* Classes can be used since they allow the hiding of implementation details
* Doing operations on the ADTS is just calling methods of the class
* ADTs are mathematical abstractions
* ADT can be same as interface or a class with some characteristics

Which Operations should be inside an ADT
* Design decision of programming
* When implementing an ADT be careful of not exposing implementation details.

Arrays
* They are objects to a very limited extent
* There is no keyword with which all arrays are declared