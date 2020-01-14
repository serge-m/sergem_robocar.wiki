Hardware of the robocar is very similar to the one used in donkeycar project. I used a chassis from the stock RC car [Absima Abs1](https://www.absima.shop/RC-CARS/RC-Off-Road-Electric/1-10-EP-Sand-Buggy-ASB1-4WD-RTR-waterproof-incl-bat-charger-.htm?shop=absima_en&SessionId=&a=article&ProdNr=12203&t=17960&c=19052&p=19052).

![robocar hardware](img/hardware/robocar-full-view.jpg) 

The major difference is the added arduino board that serves as a proxy between PCA9685, RC receiver and Raspberry Pi. 

Donkeycar standard hardware looks like this:

![Donkeycar standard architecture](img/architecture_donkeycar_bb.png)

Robocar architecture:

![sergem robocar architecture with arduino](img/architecture_robocar_bb.png)

Here is how it looks like:

![robocar hardware 1](img/hardware/robocar-hardware1.jpg)

![robocar hardware 2](img/hardware/robocar-hardware2.jpg)


## Power supply
We use Li-Po 11.4 V battery with UBEC 5V 3A converter as power supply for raspberry pi. 
The power supply is connected using pins 4 and 6 of raspberry pi. 
![raspberry-pi-power-supply-with-ubec-5v-3a](img/hardware/raspberry-pi-power-supply-with-ubec-5v-3a.jpg)

Raspberry pi pinout: [https://pinout.xyz/](https://pinout.xyz/#)




## Why adding arduino?
Some reasons to use arduino as a proxy:
* Ability debug hardware interaction without raspberry (one can connect the arduino to any PC via USB) 
* Arduino serves as a dedicated controller for reading PWM signals from RC receiver. It is possible to do it with raspberry, but it would take away some CPU cycles (probably)
* it is cheap (2-10 Euros) 
* Additional layer of protection of Raspberry against high currents in the car (not sure)


