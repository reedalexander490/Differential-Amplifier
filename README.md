# Differential-Amplifier

Run conditions and Plot outputs:

<img width="621" height="333" alt="image" src="https://github.com/user-attachments/assets/ece392fa-642e-4966-954e-f31e85da248c" />


Parametric Analysis: 

<img width="619" height="26" alt="image" src="https://github.com/user-attachments/assets/5b5a1fbd-9545-4946-86fc-e95e073eeafd" />


We ran two types of simulations simultaneously. The first one is a DC simulation to get the operation points of the MOSFETs and the small signal gain over low frequencies. The AC simulation was to get the phase and frequency response over higher frequencies. The outputs are the phase in degrees and the magnitude of the output voltage relative to the input voltage. 

We also have a variable set to a specific voltage range that will be used to see the range of regions of operations in the MOSFETS.

Remember that ‘vcm’ is only used whenever we are trying to measure common mode. In differential mode, where we need to calculate phase and gain, we are not using this as the transistors are being biased in the wrong way. 







Schematic:

<img width="616" height="380" alt="image" src="https://github.com/user-attachments/assets/76496db0-2c62-435d-a03e-fba7fb5ef6ea" />


Table 1:
For the second table, we tried adding a bias to the transistors (Vb) of -200mV, and AC magnitude of 500mV at Vin.
<img width="612" height="280" alt="image" src="https://github.com/user-attachments/assets/fbb14e4c-6def-499c-89e1-64c44a747ad2" />


For the first test, we included a miller capacitor as 1fF and a resistance of 50k. This pushed our graph to give a response of 60DB total and a phase response of about 90 degrees at 0DB.

<img width="622" height="308" alt="image" src="https://github.com/user-attachments/assets/aa535012-a2dd-4e80-8f59-f8072778bc89" />


After inputting those values and running a simulation, this is the output we have for the gain and phase:

Those simulation results, compared with the required values for the amplifier, do make sense. If we draw a horizontal imaginary line at 0DB, we will see that our phase response is about 30 degrees. This means that the phase margin is at least 150 degrees (180-30 degrees). The decibels are also right, at exactly 60.  

Regarding how to calculate the loop capacitance and resistance, we shoot for something greater than 1200MHz. We can use this formula to set the poles:
 = RC
 = 1/tau
Where the resistance is easily controlled so the pole easily changes based on the resistance. In the end, we got a resistance of 1k ohms and a capacitance of 10fF.


MOSFETs Regions of operations:

<img width="567" height="453" alt="image" src="https://github.com/user-attachments/assets/fa85e157-e521-4033-a261-e64c4b4897c7" />

To see the voltage ranges in the common range to see how all transistors are in saturation, we have to run a parametric analysis, that is, we input a range of voltage and display the region of operation of each transistor. After running the parametric analysis, here are the results:

The operation in which all transistors, in common mode, are in saturation is between about -150mV and 700mV. 

Conclusion:

After choosing the values and setting up the circuit topology, we were able to get results that matched the requirements for the amplifier. Our initial design was using a cascode to have a thousand gain in the first stage and the second stage we would fix the frequency response and phase margin. However, we decided to choose another topology as biasing transistors in cascode is an extremely hard task. 
After that, we decided to choose the current mirror topology that mirrors the current based on a transistor that serves as a current source. This would make the gain in the first stage times the gain in the second stage higher than 1000. To control the current going through, we chose specific values for W/L that would suit the design. Then, we tested the operating points in common mode and got values that had a swing from a lower voltage to a higher voltage. 

