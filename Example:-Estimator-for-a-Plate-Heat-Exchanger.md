In this example we will develop an estimator for a plate heat exchanger (PHEX) which is inspired by the work of Grunert et al. from 2015 ([DOI](https://doi.org/10.1109/CCA.2015.7320673)).

## Creation of the System

The PHEX is already modeled as an ODESCA_Component. You can find it in the folder Examples->Components under the name OCLib_PlateHex. If you need help creating a custom component, please refer to our [Getting Started Section](https://github.com/odesca/ODESCA/wiki/Getting-Started).

Having modeled the PHEX, we are able to create an instance of it.
```Matlab
PHEX_comp = OCLib_PlateHex('myPHEX')
```
As you should see in the Command Window, the properties of the created component are still quite empty. The reason is a so called construction parameter which needs to be predisposed here. This parameter is the number of nodes in which the PHEX is divided. In every node, the internal states such as temperature and massflow are considered locally constant. The number of nodes affects the number of states, therefore, this parameter needs to be set before MATLAB can create any equations. We will divide the PHEX in 3 nodes.
```Matlab
PHEX_comp.setConstructionParam('Nodes',3)
PHEX_comp % looking at the properties again
```
Now, looking at the properties again, you should see that the equations have been calculated for 6 states (3 temperatures on the primary and 3 on the secondary side). For more information about the properties, please refer to our [Class Documentation Section](https://github.com/odesca/ODESCA/wiki/Getting-Started). 

Take a look at all the properties of the component. The only missing fields are inside the property 'param'. In the next step we will complete the component by setting all the parameters. 
```Matlab
PHEX_comp.setParam('cHex', 500);             
PHEX_comp.setParam('mHex', 1.154);       
PHEX_comp.setParam('Volume1', 0.216*10^(-3));
PHEX_comp.setParam('Volume2', 0.24*10^(-3));
PHEX_comp.setParam('HexArea', 0.216);
PHEX_comp.setParam('RhoFluid', 998);
PHEX_comp.setParam('cFluid', 4182); 
```
As you can read in the original paper, the thermal transmittance between primary and secondary side is given by a characteristic curve with three optimized parameters. 
TODO: OCLib_HeatTransferFit

TODO: sensor outlet temperature and return temperature + tube

To work with the model, we need to create an ODESCA_System out of the components.
```Matlab
PHEX_sys = ODESCA_System('myPHEXSystem',PHEX_comp)
```

## Creation of the Estimator



