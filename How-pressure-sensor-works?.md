## Property of my pressure sensor

The resistance value of the pressure sensor varies with the change of the force on it. The more force on it, the less resistance value it has. When there is no force on it, the resistance value is infinity. If we press it, its resistance value is between 10KΩ to 30KΩ.

***

## How it works?

Build the circuit below. We can detect if there has a force on it by measure the voltage difference of two sides of R1.

![](https://github.com/HanqingNie/Whac-A-Mole-game-with-pressure-sensor/blob/master/Pressure%20sensor.png?raw=true)

According voltage division, the voltage difference of two sides of R1 is 5V*(R1/(R1+R0)). When there is no force on the pressure sensor, the resistance value is infinity. So the voltage measured is 0. When there is some force on it. the voltage measured will increase. When the pressure sensor is pressed, its resistance value is between 10KΩ to 30KΩ, so the range of measured voltage is 2.5V-1.25V. if we set a threshold value as 1V, we can detect pressure. 