# 4DoF Servo Drive Circuit
Using 2 555 timers for Oscillator, PWM circuits and a Potentiometer to operate a Servo Arm with a Gripper allowing 4DoF.

## Video

## Overview
<img width="535" height="570" alt="image" src="https://github.com/user-attachments/assets/a8d485c4-7596-4102-b79e-4121c5f978a2" />

The 555 oscillator is an astable circuit meaning it is constantly moving between states allowing it to dictate the period between pulses. In this case it oscillates at a 50Hz frequency giving a 20ms period.
Pins 2 and 6 are joined to C1 so the chip retriggers itself. C1 charges through R1 and R2 until it reaches 2/3 VCC, after which it discharges through R2 until it falls to 1/3 VCC where the cycle repeats. 
The discharge has less resistance meaning the output of the oscillator is HIGH for most of the 20ms interval and LOW for a very short time. 
When the oscillator pulses LOW, pin 3 pulls PWM pin 2 below 1/3 VCC setting the internal bistable of the PWM (Fig. 4), meaning its output goes HIGH and C2 discharges. Once discharged, C2 recharges through R3 until it reaches threshold voltage where the bistable resets, output goes LOW and C2 is discharged again. 

The potentiometer wiper is wired to PWM pin 5 to set threshold voltage. At higher threshold voltage C2 takes longer to reach threshold so the pulse width increases, (see equation below).  

Equation derived from equation 5.19.3 [13] by dividing by C, substituting VCC for V and rearranging for t: 
```math
t = R_3 C_2 \ln\left(\frac{V_{CC}}{V_{CC} - V_C}\right)
```

The servo's board compares the pulse width t with its internal feedback pot (its actual position) and drives the servo until the two match. 

The reservoir capacitors (2200µf and 470µf) across the supply as well as the 10µf and 0.1µf capacitors at the servo absorb current spikes which the servo draws preventing rail dips which could cause jittering. 

## Parts Used

## Design Process

## Technical Challenges

## Physical Build

## Reflection
