## Requirements
The tool ODESCA was developed under MATLAB version R2016a. Therefore the correct functionality of the tool is not guaranteed for older MATLAB releases.

### Required licenses

*  MATLAB (R2016a or later)
*  Control System Toolbox
*  Symbolic Math Toolbox 

The base tool will work with these three licenses. However there are some functions which require additional licenses, e.g.: the function for the creation of nonlinear Simulink models for which the Simulink License is required or some functions of the class Util.

# Installation

What follows are more detailed install instructions.

1. Download the [Zip](https://github.com/odesca/ODESCA/archive/master.zip) file.

2. Unzip the package to a location your choice.  

3. Start MATLAB and open the folder `` ODESCA-master ``.
    
4. Open the file 
``` Matlab
addODESCAPaths.m
```
5. Run the file and add ``addODESCAPaths.m`` to the current search path. 

6. On a clean run the command window should look like this:

```Matlab
>> addODESCAPaths
Symbolic math toolbox license has been checked out successfully.
Control system toolbox license has been checked out successfully.
Pathes added.
Version of ODESCA: v1.1
>> 
``` 
7. By using the command 
```Matlab
>> savepath folderName\pathdef.m
``` 
it is unnecessary to do the installation all over again at the beginning of each future session. To automatically use the saved search path in a future session, specify folderName as the MATLAB startup folder.

**At this point ODESCA is ready to use.**

***

Examples and more information how to use ODESCA can be found in the [Getting Started](https://github.com/odesca/ODESCA/wiki/Getting-Started) section.