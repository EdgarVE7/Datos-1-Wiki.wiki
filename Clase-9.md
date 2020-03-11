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

