# 4DoF Servo Drive Circuit
Using 2 555 timers for Oscillator, PWM circuits and a Potentiometer to operate a Servo Arm with a Gripper allowing 4DoF.

## Video

## Overview
<img width="535" height="570" alt="image" src="https://github.com/user-attachments/assets/a8d485c4-7596-4102-b79e-4121c5f978a2" />

The 555 oscillator is an astable circuit meaning it is constantly moving between states allowing it to dictate the period between pulses. In this case it oscillates at a 50Hz frequency giving a 20ms period.
Pins 2 and 6 are joined to C1 so the chip retriggers itself. C1 charges through R1 and R2 until it reaches 2/3 VCC, after which it discharges through R2 until it falls to 1/3 VCC where the cycle repeats. 
The discharge has less resistance meaning the output of the oscillator is HIGH for most of the 20ms interval and LOW for a very short time. 


## Parts Used

## Design Process

## Technical Challenges

## Physical Build

## Reflection
