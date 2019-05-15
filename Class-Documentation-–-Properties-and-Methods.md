In this section the classes are documented with their methods and properties. Only the methods which have public access are listed because all protected and private methods can and must not be used by the user. All properties are READ ONLY and can only be modified within the methods of the classes.


# Class structure

The tool is based on object-oriented classes.  
Meaning of colors:
*  Yellow: Classes provided by MATLAB
*  Gray:   Abstract Classes, provide functionalities but cannot be instanced
*  White:  Classes which can be instanced and be used by the User
*  Blue:   Representation of classes created by the User

![Class_structure](https://github.com/odesca/Documentation/blob/master/ClassDiagram.jpg)

*  [BaseClass](https://github.com/odesca/ODESCA/wiki/Class-Documentation-%E2%80%93-Properties-and-Methods/#BaseClass) 
This class is used to keed track of the ODESCA version an instance of a class was created in if it was saved and loaded again.

*  [Object](https://github.com/odesca/ODESCA/wiki/Class-Documentation-%E2%80%93-Properties-and-Methods/#Object)
The class Object owns the properties and methods to store differential equationsystems of the form 

