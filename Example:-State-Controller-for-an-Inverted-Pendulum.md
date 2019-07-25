In this example we will develop a state controller for an inverted pendulum. The inverted pendulum is an example commonly found in textbooks and research literature. Its populatity derives in part from the fact that it is unstable without control. Futhermore the dynamics of the system are nonlinear. The task of the state controller is to balance the pendulum, by applying a force to the cart that the pendulum is attached to. 
In order to develop a state controller, a system is needed. 

## Creation of the Components

The pendulum is already modeled as an ODESCA_Component. It is placed in the folder Examples->Components with the name OCLib_Pendulum. More informations on how to create a custom component, please refer to out [Getting Started Section](https://github.com/odesca/ODESCA/wiki/Getting-Started).

Having modeled the pendulum, we are able to create an instance of it.

```Matlab
MyPendulum = OCLib_Pendulum('Pendulum');
```
In the next step we will complete the component by setting all parameters. M0 and M1 describe the mass of the cart respectively the weight at the end of the pendulum. For these paramters we set 4 kg and 0.36 kg. The length to pendulum center of mass l_s is 0.451 m. Theta, mass moment of inertia of the pendulum, is set to 0.08433 kg*m^2. 10 kg/s we set for the speed proportional friction constant Fr. For the gravity g and the coefficient of friction for pendulum we set 9.81 m/s^2 and 0,00145 kgm^2/s.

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

After we created and paramierzied all the components, we can now create an ODESCA_System. To initialze the system with the pendulum use the following expresssion:

```Matlab
PendulumSys = ODESCA_System('MyPendulumSys',MyPendulum);
``` 
