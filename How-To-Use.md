# How To Use

To use ODESCA, it’s important to understand that object-oriented base. Because everything is made out of classes, you can use them in the console after creation. The data can be manipulated with the methods and the instances can be passed to functions. You find a detail information about the classes in the ODESCA CLasses section 

The workflow in a new project typically follows these steps:
*	[Creating the components](https://github.com/odesca/ODESCA/wiki/How-To-Use/#Creation)
[create an anchor](#anchors-in-markdown) (if not already created in other projects or as standard components)
*	Creating instances of the components and parameterize them
*	Creating system and connecting all components
*	Analyzing the system mathematically (and creating a model of it)

In the following sections the three steps are described in more detail with examples.

(#Creation-of-a-custom-component)
(#some-markdown-heading)
For the creation and parameterization of the differential equations, components are needed. These components (E.g.: Pipes, Sensors, etc.) all have unique equations which have to be modeled.  For this purpose a sub class of ODESCA_Component has to be created. A blueprint for these custom components can be found in the folder Library/Components in the file ODESCA_Component_Template. To generate a custom component, use the utility funtion

```Matlab
ODESCA_Util.createNewComponentFile()
```
This method will open a dialog for the creation of a new component file. In this guide we are going to build a system out of two RC elements. Therefor we need to create a new compoment. In the open dialog we type the name in the section Name, for example 'RCelement'. After selecting a folder for the save location, click the 'Create Component' button. 
The file should open automatically.

Inside the file there are three sections which are marked as “User editable” where the differential equations system has to be described. Note that every change outside these sections (aside of the renaming of the file described above) may lead to an invalid component.

The first section is the “Definition of construction parameters”. In this section every numeric variable necessary to create the equations can be defined in the array constructionParamNames. The names of the construction parameters have to be in this array as strings (E.g.: for the RC-element no construction parameters are needed. So the array and the parameter area would look like below.).

```Matlab
%==============================================================
%% DEFINITION OF CONSTRUCTION PARAMETERS (User editable)
%==============================================================          
 
constructionParamNames = {};
 
%==============================================================

```