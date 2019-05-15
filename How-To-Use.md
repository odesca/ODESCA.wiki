# How To Use

To use ODESCA, it’s important to understand that object-oriented base. Because everything is made out of classes, you can use them in the console after creation. The data can be manipulated with the methods and the instances can be passed to functions. You find a detail information about the classes in the ODESCA CLasses section 

The workflow in a new project typically follows these steps:
*	[Creating the components](#Creation-of-a-custom-component) (if not already created in other projects or as standard components)
*	[Creating instances of the components and parameterize them](#Creating-instances-of-the-components-and-parameterize-them)
*	Creating system and connecting all components
*	Analyzing the system mathematically (and creating a model of it)

In the following sections the three steps are described in more detail with examples.


# Creation of a custom component

For the creation and parameterization of the differential equations, components are needed. These components (E.g.: Pipes, Sensors, etc.) all have unique equations which have to be modeled.  For this purpose a sub class of ODESCA_Component has to be created. A blueprint for these custom components can be found in the folder Library/Components in the file ODESCA_Component_Template. To generate a custom component, use the utility funtion

```Matlab
ODESCA_Util.createNewComponentFile()
```
This method will open a dialog for the creation of a new component file. In this guide we are going to build a system out of two RC elements. Therefor we need to create a new compoment. In the open dialog we type the name in the section Name, for example 'RCelement'. After selecting a folder for the save location, click the 'Create Component' button. 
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

After the creation of the custom component class files, instances of these classes can be created. These instances can be modified and parameterized before they are added to a system. 
