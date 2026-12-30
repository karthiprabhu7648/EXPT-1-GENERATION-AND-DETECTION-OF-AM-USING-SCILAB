# EXPT-1-GENERATION-AND-DETECTION-OF-AM-USING-SCILAB
Generation and detection of Amplitude Modulation (AM) using SCILAB. This experiment demonstrates the generation of AM signals by varying the carrier amplitude according to the message signal and the recovery of the original message signal using envelope detection. Includes simulation and waveform analysis.
# AIM: 
To generate and detect the amplitude modulation and demodulation using 
SCILAB and to calculate modulation index of AM. 
# EQUIPMENTS REQUIRED 
 Computer with i3 Processor 
 SCI LAB 
# THEORY: 
Modulation can be defined as the process by which the characteristics of carrier 
wave are varied in accordance with the modulating wave (signal). Modulation is 
performed in a transmitter by a circuit called a modulator. 
Need for modulation is as follows: 
 Avoid mixing of signals 
 Reduction in antenna height 
 long distance communication 
 Multiplexing 
 Improve the quality of reception 
 Ease of radiation. 
Amplitude Modulation is the process of changing the amplitude of a relatively high 
frequency carrier signal in proportion with the instantaneous value of the modulating 
signal. The output waveform contains all the frequencies that make up the AM signal and 
is used to transport the information through the system. Therefore the shape of the 
modulated wave is called the AM envelope. With no modulating signal the output 
waveform is simply the carrier signal. Coefficient of modulation is a term used to 
describe the amount of amplitude change present in an AM waveform. There are three 
degrees of modulation available based on value of modulation index. 
1) Under modulation : m<1, Em < Ec 
2) Critical modulation: m-1, Em = Ec 
3) Over modulation: m>1, Em > Ec 
Note: Keep all the switch faults in off position 
# Algorithm  
1. Define Parameters 
First, define the parameters for your signals: 
 Carrier frequency (fc) 
 Modulating signal frequency (fm) 
 Sampling frequency (Fs) 
 Duration of the signal (T) 
2.Create a time vector based on the sampling frequency and duration. 
3. Create Modulating Signal 
Define the modulating signal (message signal). 
4. Create Carrier Signal 
Define the carrier signal. 
5. Perform Amplitude Modulation 
Multiply the carrier signal by the modulating signal plus 1 (to ensure the modulation 
depth). 
6. Plot the Signals 
Visualize the modulating, carrier, and modulated signals. 
7. Demodulate the AM Signal 
To demodulate, you can use envelope detection. One way is to rectify the signal and then 
apply a low-pass filter.  
8. Plot the Demodulated Signal 
Visualize the demodulated signal. 
9. Compare Signals 
Compare the original modulating signal with the demodulated signal. 
PROCEDURE 
 Refer Algorithms and write code for the experiment
 Open SCILAB in System 
 Type your code in New Editor 
 Save the file 
# TABULATION
<img width="1200" height="1600" alt="WhatsApp Image 2026-12-30 at 1 19 06 PM" src="https://github.com/user-attachments/assets/81232250-daec-424d-a00e-cd06f1c555a0" />


# CALCULATION
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-30 at 1 19 59 PM" src="https://github.com/user-attachments/assets/6728bfc3-8e83-4aa9-b619-f6a9c19cb6a6" />
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-30 at 1 20 32 PM" src="https://github.com/user-attachments/assets/c468c4f0-2b21-48cc-8386-01598cd091dc" />



# MODEL GRAPH 
<img width="1600" height="1200" alt="WhatsApp Image 2026-12-30 at 1 21 29 PM" src="https://github.com/user-attachments/assets/ee14cd91-da40-4a00-9183-56949933d733" />


# RESULT
Thus the Amplitude modulated (AM) using scilab was successfully generated.


