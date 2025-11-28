# RADARRANGEEQUATION
# RADAR-range-using-PYTHON

Aim:
To calculate the maximum range of a radar system using the Radar Range Equation and verify the results through Python programming.

Theory:
The Radar Range Equation is a fundamental formula used in radar system design to determine the maximum range at which a radar can detect a target. It is given by:


Procedure
1.	Set Up the Python Environment: Ensure that Python is installed on your system. You can use Anaconda for managing Python packages and environments, or any other Python IDE of your choice.
2.	Import Necessary Libraries: Import the math library in Python.
3.	Define the Radar Range Equation Function: Create a function to calculate the maximum range using the Radar Range Equation.
4.	Input Parameters for the Radar System: Define the input parameters such as transmitted power, transmitter gain, receiver gain, radar frequency, radar cross section, and minimum detectable power.
5.	Calculate the Maximum Range: Use the function to calculate the maximum range of the radar.
6.	Execute the Program: Run the Python script to calculate and display the maximum range of the radar.

Program:
```
G = 40;
eta = 0.5;
Ae = 1;

Smin = 1e-10;

Ppeak= 2000:100:10000; 

Rmax_values = zeros(1, length(Ppeak));

for i = 1:length(Ppeak)
    Rmax_values(i) = ((Ppeak(i) * G * eta * Ae) / (16 * %pi^2 * Smin))^(1/4);
end

clf;
subplot(1,3,1);
plot(Ppeak, Rmax_values);
xlabel('P_{peak}');
ylabel('R_{max}');

clear "G" "Rmax_values" "Ppeak";
Ppeak = 5000;
G = 10:5:100;
Rmax_values = zeros(1, length(G));

for i = 1:length(G)
    Rmax_values(i) = ((Ppeak * G(i) * eta * Ae) / (16 * %pi^2 * Smin))^(1/4);
end

subplot(1,3,2);
plot(G, Rmax_values);
xlabel("G");
ylabel("R_{max}");

clear "G" "Rmax_values" "Smin";
G = 40;
Smin_values = logspace(-12, -8, 50);
Rmax_values = zeros(1, length(Smin_values));

for i = 1:length(Smin_values)
    Rmax_values(i) = ((Ppeak * G * eta * Ae) / (16 * %pi^2 * Smin_values(i)))^(1/4);
end

subplot(1,3,3);
plot(Smin_values, Rmax_values);
xlabel("S_{min}");
ylabel("R_{max}");
```
Output waveform:

![f070b46d-baeb-45b2-b46a-9042f6b5f065](https://github.com/user-attachments/assets/ac208c5e-9ab0-4d72-b495-f1a3eb9eb40b)

Tabulation


![0be151b2-97cc-44cd-b1d4-7fe78e272c98](https://github.com/user-attachments/assets/d922c180-83f2-4c8a-a109-bdddf1e0b425)


Result:

Thus, the maximum range of a radar system using the Radar Range Equation is verified through a Python program.
