# Background

### Objective

The goal of this project was to create a working prototype of a boxing mitt that collects data of punch acceleration in order to identify the type of motion by the user as well as measuring the force of the punches thrown.

### Project Description

The Smart Boxing Glove is a system that can detect the types of punches the user is throwing using a simple neural network algorithm. Inside the glove is the MMA8451 triple-axis accelerometer and three impact sensors. The accelerometer is wired to a raspberry pi using I2C connections and the impact sensors are wired to an Arduino. The Arduino serves as an ADC for the impact sensors so the data can be read into the raspberry pi. 

### Purpose

Having someone train you in a fighting style or martial art can be expensive and time restricting. The system that we designed is meant to bypass the need for a human trainer so you can train just as effectively on your own at a faction of the cost. The system uses acceleration data from the accelerometer to “guess” what kind of punch the user throwing but further development would allow the user to see how accurate each different punch is the perfect version of that punch (i.e. how good your jab is to a professional boxer’s jab). This would allow a user to train as if a professional boxer were right there with helping them correct their form.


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

![Hardware Diagram](https://github.com/hughest6/ECE387GroupProject/blob/master/Smart%20Belt%20Wiring%20Diagram%20.jpg)

The original design for the Smart Belt only included the Raspberry Pi, an accelerometer, the pressure sensors, and a power source. The flaw with this design was that it did not account for the analog output of the FlexiForce pressure sensor, which could not be read directly by the Raspberry Pi without an external ADC. This problem was solved by incorporating an Arduino Uno into the design, taking in the analog data and sending it in digital form to the Pi.
To construct our system, we embedded the accelerometer on the top of the glove so that it is laying on the back of the user’s hand. The three impact sensors were routed inside the glove to rest on the user's knuckles. We mounted the raspberry pi and Arduino onto a tactical belt so that they were out of harm’s way and routed all of the connections from the glove, through a long sleeve shirt, down to the belt. The MMA8451 accelerometer was wired to the pi with V_in to pin 1, SDA to pin 3, SCL to pin 5, and ground to pin 9. The impact sensors work as variable resistors to differences in physical pressure, so a simple voltage dividing circuit was made for each sensor and connected to the analog inside of the Arduino. The Arduino was then connected via USB to the raspberry pi. The pi receives power from an external battery pack. 

The Raspberry Pi serves as the brain of the belt. As shown above, it takes data from both the Arduino and the Accelerometer. All calculations using the data were performed by the Pi. The Pi is powered by a 300 mAh mobile charging pack, with the Pi providing power to the Arduino Uno and all other sensors.

**Bill of Materials**

![Bill of Materials](https://github.com/hughest6/ECE387GroupProject/blob/master/Bill%20of%20Materials.PNG)

### Software

We created an elementary neural network that uses punch data from the different kinds of punches (jab, hook, and uppercut) to predict the type of punch thrown. We first “trained” the system by getting data for the three types of punches. Each punch was thrown 20 times while wearing the system to serve as a base point for the system. This data set is then compared to the data of each punch thereafter to guess the type of punch the user threw.


# Demos


[Code Demo](https://youtu.be/xL-zxXR8ugY)

[Prototype Demo](https://youtu.be/f9SEsdFBfK4)
