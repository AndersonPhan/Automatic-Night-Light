# Automatic-Night-Light
The purpose of this project is to create an automatic night light using a LDR (Light Dependent Resistor) as the sensor. This project focuses on using numerous operating regions of the NPN bipolar junction transistors to achieve the functionality of night light. 

## Introduction
The bipolar junction transistor (BJT) relies on two types (n- and p-type) of semiconductor for its operation, hence the name “bipolar”. BJTs can be used in digital logic, as well as analog circuits, such as amplifiers, switches or oscillators. Current flow in a BJT is primarily due to the diffusion of the carriers that are dominant in the type of BJT being used. The BJT has three terminals, called the collector, base, and emitter. A voltage bias or a current applied to the base of the BJT controls the current flowing between the collector and the emitter. By varying the potentials on all three terminals of the BJT three modes of operation of the BJT can be realized: cut-off, active, and saturation. <br>

The light dependent resistor’s (LDR) resistance ranges from 1kΩ to 40kΩ depending on the light level. Whenever the LDR detects light the LDR’s resistance is set to around 1kΩ.  Whenever the LDR detects darkness the LDR’s resistance is set to around 32kΩ 

The diode limits the voltage going through the LED, ensuring that the LED does not burn out. It also helps regulate voltage, as the Red LED only needs around 2 volts to light up. <br>

## Parts List

1) Tektronix DMM 4020 Digital Multimeter 
2) Keithley 2230 Triple Channel DC Power Supply 
3) 1x Breadboard 
4) 1x LDR (Light Dependent Resistor) [Resistance varies from 1kΩ to 40kΩ] 
5) 2x BC547 NPN Transistor 
6) 1x Red LED 
7) 1x IN005 diode 
8) 1x Potentiometer (up to 10k) 
9) 1x Resistor 1k Ohms 

## Circuit Diagram

### Figure 1: Night Light Circuit Diagram
<table>
  <tr>
    <td align="center">
      <img width="896" height="435" alt="image" src="https://github.com/user-attachments/assets/8136f2ef-e9a7-4234-9481-40bf72867c71" /><br>
      LDR detecting light (R = 1 kΩ)
    </td>
    <td align="center">
      <img width="890" height="425" alt="image" src="https://github.com/user-attachments/assets/f70c4bb9-2cb9-439b-a42c-3d1d2d3ddd78" /><br>
      LDR detecting darkness (R = 32 kΩ)
    </td>
  </tr>
</table>

## Simulation on LTSpice

### Figure 2: LTSpice Circuit when LDR detects light
<table>
  <tr>
    <td align="center">
      <img width="899" height="404" alt="image" src="https://github.com/user-attachments/assets/1fa87899-9970-4a81-8a72-d3d05af3e438" /><br>
      LTSpice Schematic
    </td>
    <td align="center">
      <img width="899" height="393" alt="image" src="https://github.com/user-attachments/assets/d36d0a58-6e5d-48b4-9266-0ec879071395" /><br>
      Voltage measured at node V3
    </td>
  </tr>
</table>

### Figure 3: LTSpice Circuit when LDR detects darkness
<table>
  <tr>
    <td align="center">
      <img width="936" height="406" alt="image" src="https://github.com/user-attachments/assets/d3ed1d6f-5d4e-4b83-8f65-40b8a26b6600" /><br>
      LTSpice Schematic
    </td>
    <td align="center">
      <img width="936" height="415" alt="image" src="https://github.com/user-attachments/assets/ef881172-4844-44ba-80fe-f25a87434145" /><br>
      Voltage measured at node V3
    </td>
  </tr>
</table>

Note that the voltages in the LTSpice Simulation are different from the actual measured voltages due to the difference of the transistor in the simulation
.
## Lab Measurement and Discussion

### Figure 4: Transistor Operating Region Conditions
<p align="center">
  <img width="482" height="106" alt="image" src="https://github.com/user-attachments/assets/116ad49e-fc4f-4b6b-a0bb-32f61a5a3fe3" />
</p>

### Calculated Voltage into the base of Q1 BC 547 Transistor
<p align="center">
  <img width="632" height="169" alt="image" src="https://github.com/user-attachments/assets/76a8eb23-d4f3-4a2f-9722-f667016be4cf" />
</p>

There are two different functions that the circuit operates at.<br>

The first function is when the LED does not light up. This happens when the LDR detects light and has a resistance of around 1kΩ. This resistance affects the voltage going into the base of transistor Q1. After using the voltage divider equation, the voltage going into the base is calculated to be 4.91 V. This means that the transistor is in saturation region and forward biased and VBC is forward biased. This affects the overall circuit because it puts transistor Q2 into cutoff region, which means that there is no current flowing through the red LED. This is the reason why the LED does not light up when the LDR detects light. <br>

The second function is when the LED lights up. This happens when the LDR detects darkness and has a resistance of around 32k. Just like in the previous function this resistance affects the voltage going into the base of transistor Q1. After using the voltage divider equation, the voltage going into the base is calculated to be 0.316 V. This means that the transistor is in the Cutoff Region. This affects the overall circuit because the voltage at node V3, as seen in Figure 3, now remains high since transistor Q1 is in cutoff region. This puts transistor Q2 into the active region, which allows current to flow through the LED, which is the reason why the LED lights up when the LDR detects darkness. The diode helps limit the voltage going through the LED so that it does not burn out. <br>

### Measured Voltages across LED:
When Light Detected: LDR = 1.2k:
<p align="center">
V<sub>LED</sub> = 0.45 V
</p>
When Darkness Detected: LDR ~=32k:
<p align="center">
V<sub>LED</sub> = 2.6338 V
</p>
The measured volts across the LED makes sense as the red LED requires around 2V to light up. These two measurements were taken from using a digital multimeter on the circuit in Figure 5.

## Results
### Figure 5: Constructed Circuit of the Automatic Night Light
<table align="center">
  <tr>
    <td align="center">
      <img width="318" height="760" alt="image" src="https://github.com/user-attachments/assets/eba1145e-2416-4054-871d-048cefb4fbf5" /><br>
    </td>
    <td align="center">
      <img width="458" height="724" alt="image" src="https://github.com/user-attachments/assets/17f04636-3bf0-4231-a6c4-ae509bbfb58d" /><br>
    </td>
  </tr>
</table>

## References
- Futurlec 1N4001 THRU 1N4007. Accessed: 19-December-2024. url: https://www.futurlec.com/Diodes/1N4005.shtml <br>

- Futurlec 5mm Red LED Technical Data. Accessed: 19-December-2024. url: https://www.futurlec.com/LED/LED5R.shtml <br>

- Instructables Automatic Night Light. Accessed: 19-December-2024. url: https://www.instructables.com/Automatic-Night-Light-5/ <br>

- Sparkfun BC546/547/548/549/550 Accessed: 19-December-2024. url: https://www.sparkfun.com/datasheets/Components/BC546.pdf <br>
