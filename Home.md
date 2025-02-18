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
### Part 1: LED Driving Circuits
* Before building the circuit shown in Figure 1, measure the resistor values for the resistors needed in the lab (Table 1).

Figure 1
![Figure 1](https://github.com/mckenzie-pickard/BAE305-SP25-Lab-3/blob/main/IMG_3562.jpg?raw=true)
<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab-3/blob/main/IMG_3562.jpg?raw=true" width="500" height="500">
* Build the circuit as shown in Figure 1. Connect the circuit to the power source.
* When adding in the switch, make sure the pin in the middle is connected to the LED and the pin on the side is connected to ground. 
* Fill out Table 2 while using the DMM.
* Remove the switch from the circuit (Figure 1) and replace it with the transistor. The middle pin of the transistor should connect with the LED light. Add in the switch to the side of the circuit, it will be used in Figure 2. 

Figure 2
![Figure 2](https://github.com/mckenzie-pickard/BAE305-SP25-Lab-3/blob/main/IMG_3567.jpg?raw=true)
<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab-3/blob/main/IMG_3567.jpg?raw=true" width="500" height="500">
* When building Figure 2, connect a +5V power supply terminal to the switch. Connect the 1kΩ resistor to the switch and to the top pin of the transistor. 
* Connect the bottom pin of the transistor, the one not currently connected to anything, to ground. 
* Fill out Table 3 using the DMM

Figure 3
![Figure 3](https://github.com/mckenzie-pickard/BAE305-SP25-Lab-3/blob/main/IMG_3564.jpg?raw=true)
<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab-3/blob/main/IMG_3564.jpg?raw=true" width="500" height="500">
* To build Figure 3, remove the switch completely, as it won’t be used for this circuit, and replace it with the 1kΩ trimmer potentiometer. 
* The middle pin of the potentiometer should be connected with the 1k resistor from the previous circuit. The bottom end should be connected to ground and the top one to the +5V power supply terminal.
* Fill out Table 4 using the DMM.
### Part 2-Motor Driving Circuit

Figure 4
![Figure 4](https://github.com/mckenzie-pickard/BAE305-SP25-Lab-3/blob/main/IMG_3565.jpg?raw=true)
<img src="https://github.com/mckenzie-pickard/BAE305-SP25-Lab-3/blob/main/IMG_3565.jpg?raw=true" width="500" height="500">
* To build Figure 4, remove the 270Ω resistor and replace it with the 2.2Ω resistor. 
* Add in the motor, positive end connecting with the 2.2Ω resistor, and make it parallel with the LED light. This would allow the middle pin of the transistor to connect with the negative end of the motor and the negative end of the LED.
* Fill out Table 5 using the DMM

## Test Equipment
* Digital Multimeter
* DC Power Supply

## Test Procedures

* Use the DMM to measure the actual resistance of each resistor before building the circuits.
* After assembling Figure 1, make sure the LED, resistor, and switch are properly connected.
* While filling out the tables for Figures 1-2, make sure to record the voltage across the LED and resistor when the switch is on and off.
* For Figure 2, calculate current using Ohm’s Law based on measured voltage drops across known resistances using Table 3’s values.
* For Figures 3 and 4, use a small screwdriver to adjust the potentiometer voltage and resistance. When adjusting, check with the DMM to make sure you are getting the values you want.
* When determining LED brightness, connect the DMM to T2 to see whether or not the voltage changes. If the voltage doesn’t change, then the brightness isn’t changing. Use this to help determine the minimum and maximum brightness points. 
* When determining the motor’s speed and whether or not it’s moving, connect the DMM up to T2. If the voltage at T2 isn’t changing, then the speed isn’t changing. Use this method to help identify the minimum and maximum speed points. 

# Results
Table 1. Real values of the resistors.
|Resistor (Nominal Value)|Actual Value|
|:--:|:--:|
|270 Ω|268.9 Ω|
|1000 Ω|990 Ω|
|2.2 Ω| 2.2 Ω|

Table 2. Measurements in a Circuit with an LED directly connected to a switch.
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

Table 3. Measurements on a circuit with an LED Connected Through a Transistor.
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

Table 4. Controlling LED Current using a Transistor.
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

Table 5. Controlling Motor Current and Speed using a Transistor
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
## Discussion Question 1
How does the current through the LED compare between circuits 1 and 2?

* In Circuit 1, we measured the current through the LED to be approximately 11.62mA. In Circuit 2, the current throught the LED was approximately 15.79mA. The current through the LED in circuit 2 is larger as a result of the transistors ability to "amplify" the current. Since our transistor is in the saturation region, our base current into the transistor (4.31mA) is amplified by a factor of ß=3.66. This factor yields a current into the collector of approximately 15.79mA (if we neglect the voltage drop across the transistor since it is assumed to be in saturation). This result is larger than the value of 11.62mA from Circuit 1, which is limited by the voltage drop across the LED and the resistor size as shown in the calculation below:

* Current across LED = I(LED) = (5V-1.817)/(270Ω) ≈ 11.62mA. This aligns with our measured value and illustrates the effect that the transistor has on increasing the current through the LED.

Use the fine control in the power supply to make sure the transistor is in the saturation region. What should you see happen to IC as you change the voltage?

* Provided that we do not leave the saturation region, we should see that the current Ic is largely independent of the supplied voltage. This is because the Ic current will be determined simply from the gain (ß) and the base current Ib.

## Discussion Question 2
The datasheet mentions a maximum voltage drop (VCE) of 1.2V at saturation. We would like a much smaller value, such as the fraction of a volt that you measured in the first circuit across the switch, S1, when it is on. How does your measured VCE compare to the one listed in the datasheet? Do you think we are operating this transistor in the saturation region?

* In this circuit, we achieved a voltage drop across the transistor of approximately 0.024V. This is significantly lower than the maximum voltage drop (VCE) of 1.2V required to be within the saturation region. We can also prove whether we are in the saturation region or not by computing the ratio of the base current (Ib) to the collector current (Ic). Based on the values measured and recorded in *Table 3*, this calculation results in a current gain (ß) of approximately ß = (15.79mA)/(4.31mA) = 3.66. For saturation, this value should be between 5-10 or lower. Therefore, we can confirm that we are operating in the saturation region.

## Part 2-Motor Driving Circuit
## Discussion Question 1
What is the voltage drop (VCE) across the transistor (Q1) when the motor is in the Fast setting? How does this compare with the circuit that drove the LED?
* In the motor-transistor circuit, the voltage drop (Vce) across the transistor was measured to be approximately 4.64V when the motor was on the "fast" speed. In the LED-transistor circuit, the voltage drop across the transistor when the LED was at the brightest point was measured to be 0.065V. This is a significant difference that can be attributed to the fact that the motor requires much more power, so to supply the necessary current, the transistor needs to be in the active region. This is in contrast to the circuit with the LED, where the transistor will be in the saturation region and thus have a much smaller voltage drop across it.

## Discussion Question 2
How much current is going through the motor in the Fast setting? How does this compare to the current that the LED circuit used? If the switch was only just barely able to meet the current requirements of the LED, could it support the motor directly or would the transistor switch be required?

* In the Fast motor setting, the current through the motor was 48.5mA. This is significantly higher than the current through the bright LED, which was approximately 11.43mA. Therefore if the switch was only just barely able to meet the current requirements of the LED, it would not be capable of supporting the motor circuit. The overload of current through this switch would cause the switch to potentially burn out and fail. Therefore, the transistor switch is necessary to protect all of the components.

# Conclusion
In this lab, we explored the use of bipolar junction transistors (BJTs) as switches by building circuits with an LED and a motor. We observed that when the transistor in the LED circuit was fully on, it allowed maximum current to flow with a minimal voltage drop. This is indicative of a transistor in the saturation region. In contrast, when driving the motor, the transistor remained in the active region to regulate the higher current needed for the motor, resulting in a significantly higher voltage drop. This difference in behavior highlights how BJTs can switch between modes depending on the load, with their base current and gain playing a key role in their operation. A key takeaway is that BJTs are effective at amplifying base currents to drive larger currents, but the mode of operation (saturation or active) affects their performance. A transistor in the saturation region is ideal for low-power loads like LEDs and the active region is better suited for controlling higher-power devices like motors.

We also gained an opportunity to familiarize ourselves with the function and connection pins of a transistor. This involved gaining an appreciation for the pin orientation and increasing our understanding of the practical applications these transistors can have in regulating the current supplied to components within our projects.