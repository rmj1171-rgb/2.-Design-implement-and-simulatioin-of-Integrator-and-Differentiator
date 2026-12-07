# 2.-Design-implement-and-simulatioin-of-Integrator-and-Differentiator
**AIM:**
To design , implement and simulate  an integrator and differentiator circuits

**APPARATUS  and SOFTWARE REQUIRED:**
S.No	Name of the Apparatus	Range	Quantity
1.	Signal Generator	3 MHz	1
2.	DSO	30 MHz	1
3.	Dual RPS	(0 – 30) V	1
4.	Op-Amp	µA741	1
5.	Bread Board		1
6.	Resistors	1K,10K,100K,	2
7.	Capacitors	0.1µF,0.01µF	1
8.	Connecting wires and probes	As required	
9.  LT SPICE software

**THEORY:**

**INTEGRATOR**
A circuit in which the output voltage waveform is the integral of the input voltage waveform is the integrator. Such a circuit is obtained by using a basic inverting amplifier configuration if the feedback resistor Rf is replaced by a capacitor Cf . The expression for the output voltage is given as,
Vo = - (1/Rf C1 ) ∫ Vi dt

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. Normally between fa and fb the circuit acts as an integrator. Generally, the value of fa < fb . The input signal will be integrated properly if the Time period T of the signal is larger than or equal to Rf Cf . That is,
T ≥ Rf Cf

The integrator is most commonly used in analog computers and ADC and signal-wave shaping circuits.

**DESIGN:**
 
To obtain the output of an Integrator circuit with component values R1Cf = 0.1ms , Rf = 10 R1 and Cf = 0.01 µF and also if 1 V peak square wave at 1000Hz is applied as input.
We know the frequency at which the gain is 0 dB, fb = 1 / (2π R1 Cf) Therefore fb = 	 Since fb = 10 fa , and also the gain limiting frequency fa = 1 / (2π Rf Cf)
We get , R1 =	and hence Rf = 	

**DIFFEERENTIATOR:**

The differentiator circuit performs the mathematical operation of differentiation; that is, the output waveform is the derivative of the input waveform. The differentiator may be constructed from a basic inverting amplifier if an input resistor R1 is replaced by a capacitor C1 . The expression for the output voltage is given as,
Vo = - Rf C1 ( dVi /dt )

Here the negative sign indicates that the output voltage is 180 0 out of phase with the input signal. A resistor Rcomp = Rf is normally connected to the non-inverting input terminal of the op-amp to compensate for the input bias current. A workable differentiator can be designed by implementing the following steps:
1.	Select fa equal to the highest frequency of the input signal to be differentiated. Then, assuming a value of C1 < 1 µF, calculate the value of Rf.
2.	Choose fb = 20 fa and calculate the values of R1 and Cf so that R1C1 = Rf Cf.

The differentiator is most commonly used in wave shaping circuits to detect high frequency components in an input signal and also as a rate–of–change detector in FM modulators.
 
**DESIGN (DIFFERENTIATOR):**

Design an op-amp differentiator that will differentiate an input signal with fmax = 100HZ Select fa = fmax = 100 HZ = 1 / 2πRFC1
Let C1 = 0.1μF
Then RF = 1 / 2π(102)(10-7)
= 15.9KΩ
Now choose fb = 10fa = 1 / 2πR1C1 Therefore, R1 = 1 / 2π(103)(10-7)
= 1.59KΩ Since RFCF = R1C1
We get, CF = (1.59*103*10-7) / 15.9*103
= 0.01μF


**PROCEDURE:**
1.	Connections are given as per the circuit diagram
2. + Vcc and - Vcc supply is given to the power supply terminal of the Op-Amp IC.
3.	By adjusting the amplitude and frequency knobs of the function generator, appropriate input voltage is applied to the inverting input terminal of the Op- Amp.
4.	The output voltage is obtained in the CRO and the input and output voltage waveforms are plotted in a graph sheet.

 
**INTEGRATOR:**
  **CIRCUIT DIAGRAM**
  <img width="1043" height="704" alt="11d3ffe4-d66f-4c75-a0a3-58aa5c650e4a" src="https://github.com/user-attachments/assets/70df22a3-0440-4036-946a-8697ca2cf7d5" />

<img width="322" height="327" alt="image" src="https://github.com/user-attachments/assets/2682763f-68fb-49d6-b86b-361b0baa29de" />


  **MODEL GRAPH:**
<img width="1280" height="624" alt="d3a646d4-753c-43cc-8e61-5ca1f56a7687" src="https://github.com/user-attachments/assets/2be36b8f-f3c9-4083-a419-4d31f5bfc541" />
<img width="1172" height="893" alt="2d2a0870-2271-4f09-8ee9-b53db86f70a7" src="https://github.com/user-attachments/assets/21a64b49-66e3-4631-ba7f-08443445005a" />


  **TABULATION:**
 <img width="1140" height="476" alt="dfca3aea-d8c1-4e78-9650-94a5a86bcfae" src="https://github.com/user-attachments/assets/89c565c3-ce47-47ec-8d8b-b2598535a064" />

**GRAPH:**
<img width="968" height="1280" alt="0fcfcabf-942e-432f-9c8e-f371bbc8f779" src="https://github.com/user-attachments/assets/56d300b3-88aa-4eb1-b4e5-ebd10935c095" />

**DIFFERENTIATOR:**
  **CIRCUIT DIAGRAM**
<img width="1172" height="923" alt="dba373a2-641b-453f-aae7-fadad89ed531" src="https://github.com/user-attachments/assets/70951292-2f02-4b2b-9bb9-102247c6af0d" />

  **MODEL GRAPH:**
<img width="1280" height="1064" alt="b800a260-4695-4d88-b500-8b2f76f53791" src="https://github.com/user-attachments/assets/9a29d67e-f330-44c7-83fe-22e68763664c" />
<img width="1280" height="1091" alt="d9ae0829-b96e-4af6-9c69-fb2bb6f20f29" src="https://github.com/user-attachments/assets/254ae87b-c0ef-4043-861a-803c996f4156" />


  **TABULATION:**
<img width="1280" height="523" alt="543676a2-6dbb-4ab7-a05b-4564cd417e84" src="https://github.com/user-attachments/assets/d07b1b24-45db-4bc3-a163-b9cf80eb4259" />

 **GRAPH:**
 <img width="1077" height="1280" alt="20af0f7d-3294-4ea5-9968-3ef6f1d5c4d0" src="https://github.com/user-attachments/assets/5f48c609-e78c-42bd-9b50-1e5c383020f5" />


**LT-SPICE Tool:PROCEDURE:**
•	Double click on LT-Spice icon.
•	New schematic window open.
•	Pick and paste the required component from the library and draw the circuit diagram .
•	Complete the connection.
•	Save the file by giving file name.
•	Click on the run option ->click advanced open ->select Ac analysis->enter the amplitude time delay stop time value.
•	Click on the run option ->simulation window opens->place the probe ->output graph is obtained.
 
  **LT SPICE**
  **CIRCUIT and Waveform**
  **INTEGRATOR:**
  <img width="440" height="412" alt="image" src="https://github.com/user-attachments/assets/d072e285-7cd5-46f6-8a8d-d34b2b06e269" />
  <img width="347" height="332" alt="image" src="https://github.com/user-attachments/assets/2312d5a2-cd7e-4d07-93ad-9af8554c1646" />
  <img width="350" height="491" alt="image" src="https://github.com/user-attachments/assets/7c2875de-8935-45c1-87b5-d82eb09f7348" />
  <img width="365" height="472" alt="image" src="https://github.com/user-attachments/assets/ae35ca7c-489d-4fab-966b-f5652fe5a0cc" />

  **DIFFERENTIATOR:**
  <img width="335" height="355" alt="image" src="https://github.com/user-attachments/assets/ee1fee1f-58b6-407c-a1fb-a5036697760b" />
  <img width="453" height="357" alt="Screenshot 2026-12-07 135105" src="https://github.com/user-attachments/assets/e0a04162-b08e-4b4d-9b72-a37c741346f1" />
  <img width="350" height="507" alt="image" src="https://github.com/user-attachments/assets/c883b0b7-1a82-45db-9d0e-51bfead105ae" />
  <img width="362" height="502" alt="image" src="https://github.com/user-attachments/assets/d8f2af41-f0f0-40b5-a255-69cb22ed3064" />
**RESULT:**
Thus the Integrator and Differentiator are designed and simulated performance was successfully tested using op-amp IC 741 and LT SPICE.
