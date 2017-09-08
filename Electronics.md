# Wiring diagrams:

**Raspberry Pi Zero**
![Image of wiring the PIZ](https://raw.githubusercontent.com/CDPTechnologies/I2CIOServerArduino/master/diagramPiZero.png)

**Raspberry Pi 3**
![Image of wiring the PI3](https://raw.githubusercontent.com/CDPTechnologies/I2CIOServerArduino/master/diagramPi3.png)

## Raspberry Pi
In order for the system to work out of the box you need to wire the I2C pins from the RaspberryPi to the Arduino. You will also need to wire together the ground pins.

## Arduino
You will have to connect a servomotor to the arduino. Pin 11 is used to control the pwm for the servo in the "I2CServoSlave.ino" file.
