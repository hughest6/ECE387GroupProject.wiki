# Background

### Objective

The goal of this project was to create a working prototype of a boxing mitt that collects data of punch acceleration in order to identify the type of motion by the user as well as measuring the force of the punches thrown.

### Background Information

**FlexiForce Pressure Sensor**

The pressure sensor chosen was the FlexiForce piezoresistive force sensor. It has a maximum force threshold of 100lbs and is measured by the decreasing resistance caused by increased pressure on the sensor. A voltage divider was used to measure the changes in force on each of the 3 sensors.

**MMA8451 Accelerometer**

The accelerometer that was chosen for this device was the MMA8451 Triple-Axis Accelerometer. There is also a built-in 14-Bit ADC that makes it compatible with both the Raspberry Pi and Arduino.

Important Pins

* VCC: 5V DC Power Supply Pin
* GND: Ground Pin
* SDA: Serial Data Pin
* SCL: Serial Clock Pin

 
# Design Description and User's Guide

### Hardware

**Bill of Materials**

_Insert Table From Drive_

![Hardware Diagram](https://github.com/hughest6/ECE387GroupProject/blob/master/Smart%20Belt%20Wiring%20Diagram%20.jpg)

The original design for the Smart Belt only included the Raspberry Pi, an accelerometer, the pressure sensors, and a power source. The flaw with this design was that it did not account for the analog output of the FlexiForce pressure sensor, which could not be read directly by the Raspberry Pi without an external ADC. This problem was solved by incorporating an Arduino Uno into the design, taking in the analog data and sending it in digital form to the Pi.

The Raspberry Pi serves as the brain of the belt. As shown above, it takes data from both the Arduino and the Accelerometer. All calculations using the data were performed by the Pi. The Pi is powered by a 300 mAh mobile charging pack, with the Pi providing power to the Arduino Uno and all other sensors.

The pressure sensors were slotted into the knuckles of the glove, and the accelerometer was placed on the top of the glove. These were both wired through the sleeve of the shirt and down to the belt.

### Software


# Results


[Code Demo](https://youtu.be/xL-zxXR8ugY)

[Prototype Demo](https://youtu.be/f9SEsdFBfK4)

# Helpful Resources

# References