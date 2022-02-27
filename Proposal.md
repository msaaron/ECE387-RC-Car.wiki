## Project Overview
This project will utilize an existing RC car. The car will be modified to receive input from hand gestures read by an accelerometer. An ATmega328p-based system will be mounted to the driver's wrist. This system will have an accelerometer to read the orientation of the driver's hand. It may be necessary to also include a custom control board in the car, but reverse-engineering the car's radio controls would be ideal.

## Components
- ATmega328p
- 3-axis accelerometer
- nRF24L01 for wireless communication

_If it is not possible to reverse-engineer the car's communications, the following components will also be required:_
- Additional ATmega328p
- Additional nRF24L01
- H-bridge motor driver