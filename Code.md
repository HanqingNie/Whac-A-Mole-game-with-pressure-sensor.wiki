# My code can be found [here](https://github.com/HanqingNie/Whac-A-Mole-game-with-pressure-sensor/blob/master/ECE387_midterm.ino)

# Explain my code:

***

### sensorValue0=analogRead(analogPin0);    
### voltage0=sensorValue0*5/1023;

The analog reader of arduino is 10 bits. So the range of its result is from 0 to 1023. If I want to get the actual voltage, I can do the read value times 5 then divided by 1023.

***

### randNumber0=random(10);

Generate a random number between 0 to 10. This number will be used to decide if the first LED on. In the following code, I use "if(randNumber>5)" to control the LED. We also can change difficult level by changing this number.

