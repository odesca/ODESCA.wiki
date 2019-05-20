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
``
xdot 	= f(x,u)
``
``
y    	= g(x,u)
`` 
in symbolic variables. Furthermore this class provides a system to handle the parameters in the equations and methods to organize the equation system. The classes Component and System are subclasses of Object. Therefore access to all public methods of the object class is granted.

*  [Component](https://github.com/odesca/ODESCA/wiki/Class-Documentation-%E2%80%93-Properties-and-Methods/#Component)
The class provides functionality for the creation of differential equations and their parameters. 
It is used as a super class for custom components which can be added to a System.

*  [CustomComponent](https://github.com/odesca/ODESCA/wiki/Class-Documentation-%E2%80%93-Properties-and-Methods/#CustomComponent) 
The custom components are created by the user. They are representations of the different parts of system and are used to define the differential equations which describe the dynamic behavior. After a custom component class was created it can be instanced, parameterized and added to a System instance. The class file for a new custom component can be create with the method “createNewComponentFile()” of the class ODESCA_Util. For more information on the utilities, see section [Creation of a custom component](https://github.com/odesca/ODESCA/wiki/Getting-Started/#Creation-of-a-custom-component).

*  [System](https://github.com/odesca/ODESCA/wiki/Class-Documentation-%E2%80%93-Properties-and-Methods/#System)
The class System is used to combine components to a system and analyze it with mathematical approaches. Furthermore a nonlinear Simulink model can be created of the system. It is the only class in ODESCA which can be created directly by the user by calling the class constructor.

*  [SteadyState](https://github.com/odesca/ODESCA/wiki/Class-Documentation-%E2%80%93-Properties-and-Methods/#SteadyState)
For the handling and analysis of a systems steady states ``(f(x,u) = 0!)`` the class called SteadyState is used. It is the representation of a system in a chosen steady state and provides the functionality to approximate the system around the steady state. This is useful to analyze the behavior of the System the steady state belongs to. A SteadyState cannot exist without its System, so if the system is deleted, the SteadyState is deleted too.

*  [Approximation](https://github.com/odesca/ODESCA/wiki/Class-Documentation-%E2%80%93-Properties-and-Methods/#Approximation)
All approximations which are attached to a SteadyState has to be subclasses of the class Approximation which mainly serves as an interface to ensure that all approximations provide certain methods and properties. An Approximations cannot exist without a SteadyState, so if the SteadyState is deleted, the approximations is deleted too.

*  [Linear](https://github.com/odesca/ODESCA/wiki/Class-Documentation-%E2%80%93-Properties-and-Methods/#Linear)
This class is a subclass of Approximation. It represents the linear behavior of a system at the steady state the instance of this class belongs to. This makes use of the state space object (ss) of the control system toolbox and adds and improves functionalities. The main use of this class is to perform a linear analysis of a system in a steady state.

Note that all class names of the tool ODESCA start with the name ``ODESCA_``. E.g.: the system class is called ``ODESCA_System`` 
## BaseClass

The BaseClass, who could guess, is the base of all classes in ODESCA. It is abstract so it cannot be instantiated. Every other class in ODESCA is derived from this class. The main reason for the base class to exist is to keep track of the version number of ODESCA an instance of a class was create under. For this reason the class provides two hidden properties.