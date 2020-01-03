Hardware of the robocar is very similar to the one used in donkeycar project. The only difference is the added arduino board that serves as a proxy between PCA9685, RC receiver and Raspberry Pi. 

Donkeycar standard architecture looks like this:

![Donkeycar standard architecture](img/architecture_donkeycar_bb.png)

Robocar architecture:

![sergem robocar architecture with arduino](img/architecture_robocar_bb.png)



Some reasons to use arduino as a proxy:
* Ability debug hardware interaction without raspberry (one can connect the arduino to any PC via USB) 
* Arduino serves as a dedicated controller for reading PWM signals from RC receiver. It is possible to do it with raspberry, but it would take away some CPU cycles (probably)
* it is cheap (2-10 Euros) 
* Additional layer of protection of Raspberry against high currents in the car (not sure)

