**Creational Patterns**

Singleton
* 2 Focuses.
* Encapsulates knowledge about which concrete classes the system uses
* Hides how instances of the classes are created and put together.
Purpose.
* Ensure that a class has one instance, provide a global point of access to it
* Singleton ensures no other instance of a class can be created
* Exactly one instances and accessible from a well known access ´point


Abstract Factory
Purpose
* Provide an interface for creating families of related or dependent objects without specifying their 
* A single instance of ConcreteFactory os created at run time(normally)
Apply When
* A susted should be independent of how its products are created composed and represented
* A system should be configured with one of multiple families of products
* A family of related product objexts is designed to be used together and you need to enforce this constraint

**Structural Patterns**
* They are concerned with how classes and objects are composed to form larger structures
* Describe ways to compose objects to realize new functionalities
* Change composition at run time

Facade
Purpose
* To prove a unified interface to a set of interfaes in a subsystem. Facade defines a higher level interface that makes subsystem easier to use

* Collaborations: clients communicate with the subsystem by sending request to Facade,

Apply When
* You want to provide a simple interface to a complex subsystem
* You want to give simple default view of the subsystem that is good enough for the clients
* There are many dependencies between clients and the implementation classes. Facade decouples the subsystem from clients
* You want to define an entry point to a subsystem while hiding complexity.

Adapter
Purpose
* Convert the interface of a class into another interface clients expect. Adapter lets classes work together that couldn't otherwise because of incompatible interfaces
	
Apply When
* You want o use an existing class and its interface does not match the one you need


**Behavioral Patterns**

* Concerned with algorithms and the assigned of responsibilities between objects
* Describe the patterns of communication between classes or objects
* Let you concentrate on the interconnection between objects

Observer
Purpose
* Define a one to many connection. If a change is done to the one the rest must be informed

Apply When
* An abstractions has two aspects one dependent on the other.
* A change to one object requires changing others and you dont know how many others are
* An object should be able to notify other objects without making assumptions who they are

Consequences
* Decouples subject and observer
* Supports broadcast communication
* Unexpected updates: observers have no knowledge of each other’s presence they don't know the cost of each change for the overall system
* Is hard for observers to know what changed


Tarea: Investigate what is an architectural pattern and the model view controller.

Architectural Pattern
An architectural pattern is a general, reusable solution to a commonly occurring problem in software architecture within a given context. Architectural patterns are similar to software design patterns but have a broader scope. The architectural patterns address various issues in software engineering, such as computer hardware performance limitations, high availability and minimization of a business risk. Some architectural patterns have been implemented within software frameworks.

MCV
**MODEL** updates the **VIEW**
USER sees the **VIEW**
USER uses **CONTROLLER** which updates the **MODEL**

Model–view–controller (usually known as MVC) is a software design pattern commonly used for developing user interfaces which divides the related program logic into three interconnected elements. This is done to separate internal representations of information from the ways information is presented to and accepted from the user.This kind of pattern is used for designing the layout of the page.

Traditionally used for desktop graphical user interfaces (GUIs), this pattern has become popular for designing web applications. Popular programming languages like JavaScript, Python, Ruby, PHP, Java, C#, and Swift have MVC frameworks that are used for web or mobile application development straight out of the box.