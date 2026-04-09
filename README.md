# EXP-7- EVALUATION OF RADAR RANGE USING PYTHON

Aim:

To calculate the maximum range of a radar system using the Radar Range Equation and verify the results through Python programming.

Theory:

The Radar Range Equation is a fundamental formula used in radar system design to determine the maximum range at which a radar can detect a target. It is given by:
Rmax = [(Pt*Gt*Gr*λ^2*σ)/((4π)^3*Pmin)]^(1/4)

Where:

R_max = Maximum range  
P_t   = Transmitted power  
G_t   = Transmitter gain  
G_r   = Receiver gain  
λ     = Wavelength of the radar signal  
σ     = Radar cross section of the target  
P_min = Minimum detectable power

Procedure
1.	Set Up the Python Environment: Ensure that Python is installed on your system. You can use Anaconda for managing Python packages and environments, or any other Python IDE of your choice.
2.	Import Necessary Libraries: Import the math library in Python.
3.	Define the Radar Range Equation Function: Create a function to calculate the maximum range using the Radar Range Equation.
4.	Input Parameters for the Radar System: Define the input parameters such as transmitted power, transmitter gain, receiver gain, radar frequency, radar cross section, and minimum detectable power.
5.	Calculate the Maximum Range: Use the function to calculate the maximum range of the radar.
6.	Execute the Program: Run the Python script to calculate and display the maximum range of the radar.

PROGRAM
```
clc;
clear;
close;
G = 1000;            
lambda = 0.03;       
sigma = 1;           
Pmin = 1e-10;        
Pt = 1:100:10000;    
Rmax1 = ((Pt .* (G^2) .* (lambda^2) .* sigma) ./ (((4*%pi)^3) * Pmin)).^(1/4);
Pmin2 = 1e-12:1e-12:1e-9;
Pt_const = 5000;    
Rmax2 = ((Pt_const * (G^2) * (lambda^2) * sigma) ./ (((4*%pi)^3) * Pmin2)).^(1/4);
subplot(2,1,1)
plot(Pt, Rmax1)
xlabel("Transmitted Power Pt (W)")
ylabel("Maximum Range Rmax (m)")
title("Rmax vs Transmitted Power")
subplot(2,1,2)
plot(Pmin2, Rmax2)
xlabel("Minimum Detectable Power Pmin (W)")
ylabel("Maximum Range Rmax (m)")
title("Rmax vs Minimum Detectable Power")
```

CALCULATION

![WhatsApp Image 2026-04-10 at 02 36 14](https://github.com/user-attachments/assets/9724c358-bb3a-434f-8354-c5c5d3c22a11)

TABULATION

![WhatsApp Image 2026-04-10 at 02 36 49](https://github.com/user-attachments/assets/1833c56f-c59a-4280-af54-3412151fc47f)


Result:

Thus, the maximum range of a radar system using the Radar Range Equation is verified through a Python program.
