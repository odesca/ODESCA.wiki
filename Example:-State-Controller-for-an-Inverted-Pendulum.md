In this example we will develop a state controller for an inverted pendulum. The inverted pendulum is an example commonly found in textbooks and research literature. Its popularity derives in part from the fact that it is unstable without control. Furthermore, the dynamics of the system are nonlinear. The task of the state controller is to balance the pendulum, by applying a force to the cart that the pendulum is attached to. 
In order to develop a state controller, a system is needed. 

## Creation of the Components

The pendulum is already modeled as an ODESCA_Component. It is placed in the folder Examples->Components with the name OCLib_Pendulum. More information's on how to create a custom component, please refer to out [Getting Started section](https://github.com/odesca/ODESCA/wiki/Getting-Started).

Having modeled the pendulum, we are able to create an instance of it.

```Matlab
MyPendulum = OCLib_Pendulum('Pendulum');
```
In the next step we will complete the component by setting all parameters. M0 and M1 describe the mass of the cart respectively the weight at the end of the pendulum. For these parameters we set 4 kg and 0.36 kg. The length to pendulum center of mass l_s is 0.451 m. Theta, mass moment of inertia of the pendulum, is set to 0.08433 kg*m^2. 10 kg/s we set for the speed proportional friction constant Fr. For the gravity g and the coefficient of friction for pendulum we set 9.81 m/s^2 and 0,00145 kgm^2/s.

It should look similar to this:
```Matlab
MyPendulum.setParam('M0',4);
MyPendulum.setParam('M1',.36);
MyPendulum.setParam('l_s',.451);
MyPendulum.setParam('theta',.08433);
MyPendulum.setParam('Fr',10);
MyPendulum.setParam('C',.00145);
MyPendulum.setParam('g',9.81);
```

## Creation of the System

After we created and parametrized all the components, we can now create an ODESCA_System. To initialize the system with the pendulum, use the following expression:

```Matlab
PendulumSys = ODESCA_System('MyPendulumSys',MyPendulum);
``` 
For a simpler model of the pendulum, we remove the output 'Pendulum_Angle'. Therefor we use the following command:

```Matlab
PendulumSys.removeOutput('Pendulum_Angle');
```
## Linearization of the System

For the creation of a state controller, we need to linearize the modeled system of the pendulum. At first we create a steadystate and afterwards the linearization. The approximation is only accurate close to the center of the series. To create a steadystate we assume the input u0 as [0,0,0,0]. The following command creates the steadystate around the input u0.

```Matlab
ss1 = PendulumSys.createSteadyState([0,0,0,0],0,'ss1');
```
As mention earlier, the next step is to linearize. In ODESCA it is quite simple to do so. We use the steadystate stored in ss1 on the command linearize as showing here.

```Matlab
sys_lin = ss1.linearize();
```
## Creation of the State Controller

For creating a state controller, we use the following function.
```Matlab
sys_lin.createFSF();
```
This function creates a full state feedback controller with precompastion using the state space model of the linearized system calculated before. The feedback matrix K and the prefilter matrix V are calculated inside the function. Finally, the nonlinear system including the controller is created in Simulink. 

However, we already created the whole system for you in Examples->Systems->State_Controller_Pendulum. Note, that you need to run the created script in order to run the Simulink model.
