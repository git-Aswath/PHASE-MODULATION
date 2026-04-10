# PHASE-MODULATION
EXPT.NO.9	Phase Modulation using NumPy and Matplotlib

Aim

To implement and analyze phase modulation (PM) using Python's NumPy and Matplotlib libraries. Apparatus Required
1.	Software: Python with NumPy and Matplotlib libraries
2.	Hardware: Personal Computer Theory
Phase Modulation (PM) is a technique where the phase of the carrier wave is varied in proportion to the instantaneous amplitude of the input signal (message signal). Unlike frequency modulation, where the frequency is varied, in phase modulation, the phase angle of the carrier wave changes with the amplitude of the message signal.

The general form of a PM signal can be represented as:
<img width="606" height="341" alt="image" src="https://github.com/user-attachments/assets/f0d52c6f-5d9b-49c7-be47-74c319a04ef8" />

CODE
```
fm = 413;        
ac = 11.4;      
fc = 4130;       
fs = 41300;      
b = 4.7;         
t = 0:1/fs:3/fm;
em = cos(2 * 3.14 * fm * t);
ec = ac * cos(2 * 3.14 * fc * t);
efm = ac * cos(2 * 3.14 * fc * t + b * sin(2 * 3.14 * fm * t));
subplot(4,1,1);
plot(t, em);

subplot(4,1,2);
plot(t, ec);

subplot(4,1,3);
plot(t, efm);

epm = ac * cos(2 * 3.14 * fc * t + b * cos(2 * 3.14 * fm * t));
subplot(4,1,4);
plot(t, epm);
```
Algorithm

1.	Initialize Parameters:
o	Set values for carrier amplitude (AcA_cAc), carrier frequency (fcf_cfc), message frequency (fmf_mfm), sampling frequency, and phase deviation sensitivity (kpk_pkp).
2.	Generate Time Axis:
o	Create a time vector for the signal duration based on the sampling frequency.
3.	Generate Message Signal:
o	Define the message signal as a cosine wave.
4.	Generate PM Signal:
o	Apply the PM modulation formula to obtain the modulated signal.
5.	Plot the Signals:
o	Use Matplotlib to plot the message signal, carrier signal, and phase-modulated signal.
 
Result

The message signal, carrier signal, and phase-modulated (PM) signal will be displayed in separate plots. The modulated signal will show phase variations corresponding to the amplitude of the message signal.
N
