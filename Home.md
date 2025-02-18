Welcome to the BAE305-SP25-Lab-3 wiki!
# Lab Report For Lab 3 of BAE305 Spring 2025
# Lab 3: Let's Switch - Transistors as Switches
* By: Philip Caldbeck and McKenzie Pickard
* 17 February 2025

# Summary
In this lab, our group built several circuits to explore the usage of bipolar junction transistors (BJTs) as switches and how they affect the behavior in circuits that utilize an LED and/or a motor. By varying the base current, we observed how the transistors operated in either active or inactive mode, affecting the current flow and voltage drops across key components. Measurements of voltages and currents were taken at different points in the circuit to analyze the transistor’s performance in switching applications. The results indicated that in the LED circuit, the transistor was fully on, allowing maximum current to flow from collector to emitter with minimal voltage drop across it. In the motor circuit, it remained in the active region, regulating the current instead of fully switching on. The voltage drop across the transistor varied depending on its mode, demonstrating its effectiveness in controlling different loads. The results demonstrated the practical applications of BJTs as switches and how their operation affects circuit performance, showing the importance of base current in controlling the load.

## Materials
* Resistors (2.2Ω, 270Ω, 1kΩ)
* An LED
* Sliding Switch (from Sparkfun Inventor's Kit)
* Electric Motor (from Sparkfun Inventor's Kit)
* NTE 125 diode
* 1kΩ trimmer potentiometer
* TIP31C transistor

# Assembly Procedure

## Test Equipment
* Digital Multimeter
* DC Power Supply

## Test Procedures

# Results
*Table 1. Real values of the resistors.
|Resistor (Nominal Value)|Actual Value|
|:--:|:--:|
|270 Ω|268.9 Ω|
|1000 Ω|990 Ω|
|2.2 Ω| 2.2 Ω|

*Table 2. Measurements in a Circuit with an LED directly connected to a switch.
|Test Point| Voltage (Switch On) (V) | Voltage (Switch Off) (V) |
|:--:|:--:|:--:|
|T1| 4.997 | 4.997| 
|T2| 1.82 | 4.997 | 
|T3| 0.002 | 3.698|
| | | |
|Component| Voltage Across (Switch On) (V) | Voltage Across (Switch Off) (V) |
|R1| 3.15 | 0 |
|LED1 | 1.817 | 0.024 | 
|S1 | 0.006 | 3.715 | 
| | | |
| | Current Through (Switch On) | Current Through (Switch Off) |
| LED1 | 11.62 mA | 0.01 mA |

*Table 3. Measurements on a circuit with an LED Connected Through a Transistor.
|Test Point| Voltage (Switch On) (V) | Voltage (Switch Off) (V) |
|:--:|:--:|:--:|
|T2| 1.840 | 4.984 | 
|T3 (V CE)| 0.024 | 3.693 | 
|T5 (V BE)| 0.702 | 0.001 |
|T6| 4.936 | 0.001 |
| | | |
|Component| Voltage Across (Switch On) (V) | Voltage Across (Switch Off) (V) |
|R1| 3.125 | 0 |
|LED1 | 1.815 | 0.018 | 
|R2| 4.263 | 0 |
|S1 | 0.001 | 4.527 | 
| | | |
| | Current Through (Switch On) | Current Through (Switch Off) |
| LED1 (I C) | 15.79 mA | 0 A |
| R2 (I B) | 4.31 mA | 0 A |

*Table 4. Controlling LED Current using a Transistor.
| Test Point | Voltage (DIM LED) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Bright LED) |
|:--:|:--:|:--:|:--:|:--:|
|T2| 4.423 | 1.937 | 1.888 | 1.882|
|T3 (V CE)| 2.648 | 0.113 | 0.075 | 0.065 |
|T5 (V BE)| 0.595|0.632|0.641|0.645|
|T6|0.618|0.762|0.909|1.018|
| | | | | |
|Component| Voltage Across (DIM LED)| Voltage Across (Midpoint 1) | Voltage Across (Midpoint 2) | Voltage Across (Bright LED) |
|R1|0.672|3.053|3.094|3.108|
|LED1| 1.689|1.812|1.813|1.813|
|R2|0.025|0.128|0.269|0.372|
| | | | | |
|   | Current Through (DIM LED) |Current Through (Midpoint 1)| Current Through (Midpoint 2)| Current Through (Bright LED)|
|LED1 (I C)| 2.74 mA|11.25 mA| 11.42 mA| 11.43 mA|
|R2 (I B)| 4.30 mA | 4.30 mA | 4.30 mA | 4.32 mA |
|Gain (IC/IB) | 0.637|2.616|2.656|2.646|

*Table 5. Controlling Motor Current and Speed using a Transistor
| Test Point | Voltage (Slow Motor) | Voltage (Midpoint 1) | Voltage (Midpoint 2) | Voltage (Fast Motor) |
|:--:|:--:|:--:|:--:|:--:|
|T2| 4.970 | 4.958 | 4.900 | 4.835 |
|T3 (V CE)| 4.956 | 4.891 | 4.73 | 4.64 |
|T5 (V BE)| 0.604 |0.632|0.649|0.659|
|T6|0.640|0.741|0.916|1.003|
| | | | | |
|Component| Voltage Across (Slow Motor)| Voltage Across (Midpoint 1) | Voltage Across (Midpoint 2) | Voltage Across (Fast Motor) |
|R1|0.008|0.030|0.085|0.111|
|M1|0.018|0.064|0.133|0.236|
|R2|0.037|0.109|0.268|0.347|
| | | | | |
|   | Current Through (Slow Motor) |Current Through (Midpoint 1)| Current Through (Midpoint 2)| Current Through (Fast Motor)|
|M1 (I C)| 3.84 mA|17.18 mA| 35.60 mA| 48.50 mA|
|R2 (I B)| 0.03 mA | 0.13 mA | 0.26 mA | 0.34 mA |
|Gain (IC/IB) | 128 | 132.2 | 136.9 | 142.6 |

# Discussion

## Part 1-LED Driving Circuits
### Discussion Question 1
* How does the current through the LED compare between circuits 1 and 2?

### Discussion Question 2
* The datasheet mentions a maximum voltage drop (VCE) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. How does your measured VCE compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region?

In this circuit, we were able to achieve a voltage drop across the transistor of approximately 0.024V. This is significantly lower than the maximum voltage drop (VCE) of 1.2V required to be within the saturation region. We can also prove whether we are in the saturation region  or not by computing the ratio of the base current (Ib) to collector current (Ic). Based on the values measured and recorded in *Table , this results in a current gain (ß) of Therefore, we are operating in the saturation region.
Based on the VCE measurement you provided earlier (0.024V), it is significantly lower than the 1.2V specified in the datasheet as the maximum voltage drop at saturation. This suggests that your transistor is operating well below the expected VCE for saturation according to the datasheet.

Comparison with Datasheet:
Measured VCE = 0.024V (from your circuit)
Datasheet VCE (max at saturation) = 1.2V
This indicates that VCE is much lower than the maximum specified for saturation in the datasheet, which suggests that the transistor is in deep saturation, as the voltage drop is very small.

Conclusion:
Yes, the transistor is in the saturation region.
The very low VCE (0.024V) means the transistor is effectively acting as a switch, allowing most of the supply voltage to drop across the load (the LED and resistor), with very little voltage wasted across the transistor.
Your transistor seems to be working efficiently in saturation, with a very small VCE compared to the 1.2V maximum specified in the datasheet for saturation. This means the transistor is indeed in the saturation region, ensuring efficient switching with minimal power loss.

## Part 2-Motor Driving Circuit
### Discussion Question 1
* What is the voltage drop (VCE) across the transistor (Q1) when
the motor is in the Fast setting? How does this compare with the circuit that drove the
LED?

### Discussion Question 2
* How much current is going through the motor in the Fast
setting? How does this compare to the current that the LED circuit used? If the switch
was only just barely able to meet the current requirements of the LED, could it support
the motor directly or would the transistor switch be required?

# Conclusion
