# 4DoF Servo Drive Circuit
Using 2 555 timers for Oscillator, PWM circuits and a Potentiometer to operate a Servo Arm with a Gripper allowing 4DoF as part of a group project for university. A servo drive circuit like this can be used in various engineering fields e.g. biomedical for surgical procedures requiring precise movements, aerospace where servos are utilised to actuate the control surfaces of UAVs and to hold the commanded position against changing aerodynamic loads or in the manufacturing industry to control the position of industrial robot arms precisely.

## Video



https://github.com/user-attachments/assets/61f62193-3937-4dbc-9b4b-4f5df854382d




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

### Integrated circuits
| Qty | Part | Value / Type | Role |
|----:|------|--------------|------|
| 2 | 555 timer IC | NE555 (8-pin DIP) | One astable oscillator, one monostable PWM |

### Resistors
| Qty | Ref | Value (Expected) | Value (Measured) | Role |
|----:|-----|-------|------|------|
| 1 | R1 | 260000 Ω | 279942 Ω |Oscillator charge path (sets HIGH time) |
| 1 | R2 | 4300 Ω | 4329 Ω | Oscillator charge + discharge path (sets LOW trigger pulse) |
| 1 | R3 | 13000 Ω | 13636 Ω | PWM timing resistor (sets pulse width with C2) |
| 1 | VR1 | 10 kΩ potentiometer | N/A | Control voltage to PWM pin 5 (sets servo position) |

### Capacitors
| Qty | Ref | Value | Type | Role |
|----:|-----|-------|------|------|
| 1 | C1 | 0.1 µF | Ceramic/film | Oscillator timing |
| 1 | C2 | 0.1 µF | Ceramic/film | PWM timing |
| 1 | Cx | 0.01 µF | Ceramic | Oscillator pin 5 noise decoupling |
| 1 | C3 | 2200 µF | Electrolytic | Supply reservoir |
| 1 | C4 | 470 µF | Electrolytic | Supply reservoir |
| 1 | C5 | 10 µF | Electrolytic | Servo local decoupling |
| 1 | C6 | 0.1 µF | Ceramic | Servo high-frequency decoupling |

### Other
| Qty | Part | Notes |
|----:|------|-------|
| 1 | Servo motor | From Lynxmotion AL5D 4DoF arm (tested on all 5 servos) |
| 1 | Solderless breadboard | - |
| — | Jumper wire | Red = +5 V, black = 0 V |
| 1 | Bench power supply | 5 V DC |

### Test equipment
- Oscilloscope (oscillator and PWM output waveforms)
- Digital multimeter (resistor and supply checks)

### Design targets
| Parameter | Target |
|-----------|--------|
| Oscillator frequency | 50 Hz (T = 20 ms) |
| Trigger pulse (T1) | ≥ 0.3 ms |
| PWM pulse width | ~1–2 ms (1.5 ms centre) |

## Design Process

The circuit converts a DC voltage from the potentiometer to 50Hz pulses where the width of the pulse determines the servo angle. Two 555 timers are used: one for the oscillator circuit, dictating the interval at which pulses are received and emitted and one for the PWM which dictates the duration of each pulse. A single 555 timer wouldn't suffice as if width were varied, the frequency changes with it and it can't emit 50Hz pulses whilst timing a 20ms interval so one action would take priority over the other.  

The oscillator is astable meaning it has no constant state and is continuously switching back and forth between states. Pins 2 and 6 are joined to C1 so the chip retriggers itself. C1 charges through R1 and R2 until it reaches 2/3 VCC, after which it discharges through R2 until it falls to 1/3 VCC where the cycle repeats. The discharge has less resistance meaning the output of the oscillator is HIGH for most of the 20ms interval and LOW for a very short time.  

When the oscillator pulses LOW, pin 3 pulls PWM pin 2 below 1/3 VCC setting the internal bistable of the PWM, meaning its output goes HIGH and C2 discharges. Once discharged, C2 recharges through R3 until it reaches threshold voltage where the bistable resets, output goes LOW and C2 is discharged again. 

The potentiometer wiper is wired to PWM pin 5 to set threshold voltage. At higher threshold voltage C2 takes longer to reach threshold so the pulse width increases, (see equation below).  
```math
t = R3C2(\frac{Vcc}{Vcc−Vthr})
```
The servo's board compares the pulse width t with its internal feedback pot (its actual position) and drives the servo until the two match. 

The reservoir capacitors (2200µf and 470µf) across the supply as well as the 10µf and 0.1µf capacitors at the servo absorb current spikes which the servo draws preventing rail dips which could cause jittering. 

The two circuits were separated across the breadboard to isolate each one and make them easier to troubleshoot individually. Red wires were used for 5V; black wires were used for GND as a convention. Other colour wires were used for signal to and from other components e.g. capacitors, servo, potentiometer.   

The oscillator circuit was built first as it is simpler to make and test without requiring input from the potentiometer as well as output from the servo. The PWM was then built after confirming the oscillator worked and tested the servo and gripper arm separately using the potentiometer. The oscilloscope was also used on the PWM pin 3 to check the signal. 

## Technical Challenges - In order of significance

### 1. Servo Jitters
- **Problem:** The servo jittered around a set position even when the potentiometer was still.
- **Cause:** This occurs due to large current spikes when the servo motor starts moving. These cause dips and noise on the 5V rail, which affects the 555 timers and changes the pulse width.
- **Fix:** Adding stability capacitors from the reference circuit diagram: 2200 μF and 470 μF reservoirs across the main supply as well as 10 μF and 0.1 μF near the servo power pins. The large capacitors handle slow, deep dips and the 0.1 μF deals with fast, high-frequency jitters.
- **Result:** The servo moved much more smoothly.

### 2. Incorrect wiring
- **Problem:** In the initial design, the oscillator worked properly however, the PWM was unresponsive. 
- **Cause:** Incorrect reading of the circuit diagram meant pins 4 and 8 as well as 6 and 7 weren't wired together meaning signal wasn't travelling across the PWM. As well as this, we were given incorrect capacitors for C<sub>1</sub> and C<sub>2</sub> with much smaller capacitance compared to the circuit diagram.
- **Fix:** To make troubleshooting easier, the circuits were rebuilt separated across the breadboard and then tested one at a time. The oscillator was built first as it is the easier circuit to make and test as it only requires readings from the oscilloscope compared to the PWM which require input from the pot and output from the servo. Once we also got the correct values for the capacitors, the whole circuit began to work properly.

## Reflection

Overall, the project was successful despite issues along the way. The two 555 timers worked correctly where the oscillator produces a 50 Hz signal with pulse width of 1-2 ms, controlled by a potentiometer to move the servo arm. Rebuilding and testing the oscillator on its own before remaking the PWM proved to be a good troubleshooting solution allowing root causes issues to be traced more easily. 

The experience helped significantly with learning how to diagnose issues and also resolve them as well as teaching me the importance of double checking components i.e. the capacitors to ensure they have the correct values. It taught me a lot about the internal workings of 555 timers and their background theory, as well as making more complex circuits straight from circuit diagrams as opposed to recreating them from a real life images or renders.

A possible next step would be utilising a microcontroller to operate the arm through software rather than manually.
