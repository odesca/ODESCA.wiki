ODESCA is based on object-oriented programming, therefore it is relevant to understand the basic concept of the classes. After creating the classes, the data inside can be manipulated with the methods and the instances. These can be passed to functions. 

For detail information about the classes move to the [Class Documentation](https://github.com/odesca/ODESCA/wiki/Class-Documentation-%E2%80%93-Properties-and-Methods) section. 

The workflow in a new project typically follows these few steps:
*	[Creating the components](#Creation-of-a-custom-component) (if not already created in other projects or as standard components)
*	[Creating instances of the components and parameterize them](#Creating-instances-of-the-components-and-parameterize-them)
*	[Creating system and connecting all components](#Create-a-system-and-connect-all-components)
*	[Analyzing the system mathematically](#Analyzing-the-system) (and creating a model of it)

In the following sections the four steps are described in more detail with examples.


# Creation of a custom component

For the creation and parameterization of the differential equations, components are needed. These components (E.g.: Pipes, Sensors, etc.) all have unique equations which have to be modeled.  For this purpose a sub class of ODESCA_Component has to be created. A blueprint for these custom components can be found in the folder Library/Components in the file ODESCA_Component_Template. To generate a custom component, use the utility funtion

```Matlab
ODESCA_Util.createNewComponentFile()
```
This method will open a dialog for the creation of a new component file. In this guide we are going to build a system out of two RC elements. Therefor a new compoment needs to be created. 

![DiolageMatlab](https://github.com/odesca/Documentation/blob/master/Pictures-UserGuide/ODESCA_Util-createNewComponentFile(RC-element).PNG)

In the open dialog we type the name in the section Name, for example 'RCelement'. After selecting a folder for the save location, click the 'Create Component' button. 
The file should open automatically.

Inside the file there are three sections which are marked as “User editable” where the differential equations system has to be described. Note that every change outside these sections (aside of the renaming of the file described above) may lead to an invalid component.

## Definition of construction parameters

The first section is the “Definition of construction parameters”. In this section every numeric variable necessary to create the equations can be defined in the array constructionParamNames. The names of the construction parameters have to be in this array as strings (E.g.: for the RC-element no construction parameters are needed. So the array and the parameter area would look like below.).

```Matlab
%==============================================================
%% DEFINITION OF CONSTRUCTION PARAMETERS (User editable)
%==============================================================          
 
constructionParamNames = {};
 
%==============================================================

```
If no construction parameters are needed, the array have to be empty.

The construction parameters can be accessed in the two sections below. They are stored in a structure which is part of the super class ODESCA_Component. To access these parameters use the command 
```Matlab
obj.constructionParam.PARAMNAME
```
where PARAMNAME is the name given to the construction parameters in the first section.

## Definition of equations components

In the second section called “Definition of equations components” the states, inputs, outputs and parameters of the system have to be defined in the arrays stateNames, stateUnits, inputNames, inputUnits, outputNames, outputUnits, paramNames and paramUnits.
For each of these groups the names and the units have to be written to the arrays as strings. The number of units has to match the number of names. 
Each component MUST have at least one output! The other arrays can be empty if no states, no inputs or no parameters are required. 

For the example of a RC-element, it could look like this:

```Matlab
%==============================================================
%% DEFINITION OF EQUATION COMPONENTS (User editable)
%==============================================================
 
stateNames  = {'Voltage_C'};
stateUnits  = {'V'};
 
inputNames  = {'Voltage_in'};
inputUnits  = {'V'};
 
outputNames = {'Voltage_out'};
outputUnits = {'V'};
 
paramNames  = {'Resistance', 'Capacity'};
paramUnits  = {'Ohm', 'Farad'};
 
% =============================================================
```

## Definition of equations

The third section which is called “Definition of equations” is the part where the equations for the state changes (f) and the equations for the outputs (g) of the component are created. 
To define these equations, the arrays f and g of the super class ODESCA_Component have to be accessed. 
For the state equations use the command 
```Matlab
obj.f(NUM) = 
```
and for the output equations use the command 
```Matlab
obj.g(NUM) =  
```
where NUM is the number of the input in the arrays stateNames and inputNames. 
Make sure that the number of equations matches the number of states and the number of outputs defined in the second section.
The equations are defined symbolically using the symbolic variables [x1, x2 , …] for the states, the symbolic variables [u1, u2, …] for the inputs and symbolic variables with the names of the parameters for the parameters.  The equations must not contain other symbolic variables which are not states, inputs or parameters! There are two ways to access these symbolic variables:
First is to access them on the component itself by calling the arrays
```Matlab
obj.x(NUM) 
```
for the states, 
```Matlab
obj.u(NUM)
```
for the inputs and 
```Matlab
obj.p(NUM) 
```
for the parameters where the position NUM of the symbolic variable corresponds with the position of the parts in the name arrays of the second section.
For the second way of use the template generates variables with the names of the states, inputs and parameters which contain the symbolic representation.

For the example of a RC-element, it could look like this:
```Matlab
%==============================================================
%% DEFINITION OF EQUATIONS (User Editable)
%==============================================================
 
obj.f(1) = (1/(Resistance * Capacity)) * (obj.u(1) - obj.x(1));
obj.g(1) = obj.x(1);
 
%==============================================================
```
After all the sections are filled, the component is ready for use. If the equations are not created correctly (wrong number of equations, wrong symbolic variables in the equations) the component will throw error on using it. 

For a detailed example on how a component may look like, see the example “ExamplePipe” in the folder “Examples/Components/Examples”.


# Creating instances of the components and parameterize them

After the creation of the custom component class files, instances of these classes can be created. In a new skript called "RCSystem" these instances can be modified and parameterized before they are added to a system.

```Matlab
RC = RCelement('RC1')
```

If the custom component has construction parameters (like the nodes of a pipe) these construction parameters have to be set to numeric values before any other action can be made to the instance of the component. To set the construction parameters use the method 

```Matlab
setConstructionParam(paramName, value
```
After all construction parameters have been set, component will be filled with the states, inputs, outputs, parameters and equations. For this purpose, a method called 
```Matlab
tryCalculateEquations 
``` 
is called internally, which checks, if the equations are created correctly in the class. If a component does not have construction parameters, the component will be filled when an instance of it is created.

After the equations have been calculated the component can be modified in different ways. The parameters can be set with values, the position of the inputs and outputs can be changed, the name of the component can be changed and parameters can be set as inputs. 
```Matlab
RC.setParam('Resistance', 5)
RC.setParam('Capacity', 50)
``` 
An easy way to store different configurations of a component is to create a function which creates and parameterizes the component and returns it afterwards. If this function is stored in a folder which is called “+COMPONENTNAME” the function can be called by COMPONENTNAME.Function() name. The behavior is similar to a static method which creates a new parameterized version of the component. The “+”-Operator of the folder creates a new namespace. For an example see the folder “Examples/Components/Examples/+ExamplePipe”. Inside the file the concept is explained in detail. 

The components can be added to a system described in the following chapter. If one component should be added multiple times to a system with slightly different parameters (E.g.: a system could have multiple pipes with different length or radius), the component can either be copied and the copy can be modified or one component can be used and the parameters are changed between the times the component is added to a system. 

Note that a change made to a component after it was added to a system is not made to the equations of the system because the content of the component is copied to the system.


# Create a system and connect all components

To connect components, create models and analyze the equations, a system is needed. So first of all, a new instance of the class ODESCA_System has to be created. To do so call the constructor in this way by using the command 
```Matlab
ODESCA_System(name, comp)
``` 
 You can now use the arguments “name” and “comp” to specify the name of the system and the first component added to it or you can just create an empty system.
```Matlab
sys = ODESCA_System(RCsystem, RC)
``` 
After creating a new system, components can be added by using the 
```Matlab
addComponent(comp) 
``` 
method. You have to pass the component which should be added to the system as an argument of this method. It is not possible to add a component with the same name as a component already added to the system. Note that all construction parameters the component might have must be set before adding the component. Otherwise the component cannot be added to the system because of the equations cannot be created.
```Matlab
RC.setName('RC2')
 
sys.addComponent(RC)

sys.setParam('RC2_Resistance', 2)
sys.setParam('RC2_Capacity', 20) 
``` 
While adding a component its name is added to the names of the states, inputs, outputs and parameters.
This is necessary to prevent name conflict and to determine to which component the data belongs. 
E.g.: if a component named “Sensor” with a state called “Temperature” is added to the system, the name of the state changes to “Sensor_Temperature”.
Note that the properties of the component are copied to the system so a change to the instance of a component is not made to the corresponding equations in the system afterwards!

If the system only contains one component the next step can be skipped. 

Now that the system is filled with components, it is time to connect them by replacing the inputs with outputs or equations. To do so use the method 
```Matlab
connectInput(input, connection)
``` 
The argument “input” determines which input should be replaced. The argument “connection” is the thing the input is replaced with. It can either be the name of an output as a string or a symbolic expression containing numeric values and states, inputs and parameters used in the system. NOTE that it must not contain the input which should be replaced, obviously.
E.g.: if you want to connect the input of the second RC element called “RC2_Voltage_in” with the output of the first RC element called “RC1_Voltage_out” you can use the following command:
```Matlab
sys.connectInput('RC2_Voltage_in', 'RC1_Voltage_out')
``` 
If there are outputs you don’t want to appear in the system or the model, you can use the 
```Matlab
removeOutput(toRemove)
``` 
where the argument “toRemove” is the name of the output which should be removed or its position in the list of outputs.
```Matlab
sys.removeOutput('RC1_Voltage_out')
```
Now that the system is created, it can be analyzed. Furthermore, a nonlinear Simulink model can be created from it. To create a nonlinear Simulink model, use the function  
```Matlab
createNonlinearSimulinkModel(system, options)
```
of the systen class:
```Matlab
sys.createNonlinearSimulinkModel()
```

![Simulink model](https://github.com/odesca/Documentation/blob/master/Pictures-UserGuide/RCsystem-slx.PNG)

For more clarification, scripts with detailed comments that create systems can be found in the folder
“Library/Systems/Example”.


# Analyzing the system

After a system with all components is created, system can be analyzed mathematically. One way to do this is to create steady states. In a steady state the system is in an equilibrium which means the inputs and states are constant: f(x0, u0) = 0

To create a steady state the constant inputs u0 and the constant states x0 of the steady state have to be used in the method 
```Matlab
createSteadyState(x0, u0, name)
```
The method creates a new steady state and adds it to the system. The argument is name optional but helpful to give the steady state a meaningful identifier.
```Matlab
SteadyState = sys.createSteadyState([5, 5], 5, 'SteadyState')
```
After a steady state was created a linear approximation can be created. To create a linear approximation, use the method 
```Matlab
linearize()
```
The method creates a linear approximation and adds it to the steady state.

Note: To create a linear approximation, the control system toolbox has to be available. If it is not, the method will throw an error. 

To get all linearization of the steady states, use the method linear() which returns the linearizations in an array.
```Matlab
lin = linear(SteadyState)
```
Now that one or multiple linearization where obtained, a number of linear analysis method can be used. E.g.: if lin is an array of multiple linearization, the call 
```Matlab
lin.bodeplot('from', 1, 'to', n) 
```
plots the bode plot for all linearization. The options ‘from’ and ‘to’ specify that only the plot from input 1 to output number n should be displayed.
In this example there is only one bode plot to be created, so the following command can be used.
```Matlab
lin.bodeplot()
```

![Bodeplot](https://github.com/odesca/Documentation/blob/master/Pictures-UserGuide/lin-bodeplot(RCsystem).PNG)

Another example is the analysis of the stability which can be done easily for all linearization with the command 
```Matlab
lin.isAsymptoticStable()
```
The method returns an array where each entry corresponds to the linearization in the array lin. 1 means asymptotic stable.

For a detailed example on how a system analyze may look like, see the example “PipeSystem” in the folder “Examples/Systems”.