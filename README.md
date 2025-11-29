# FREQUENCY-DIVISION-MODULATION

# FREQUENCY-DIVISION-MULTIPLEXING-FDM-
## AIM
To simulate Frequency Division Multiplexing (FDM) using Scilab and observe the multiplexing and demultiplexing of multiple message signals transmitted over different carrier frequencies.

## APPARATUS REQUIRED
- A computer system
- Scilab (Latest stable version)
- Signal Processing Toolbox (inbuilt functions)

## THEORY
  Frequency Division Multiplexing is a technique in which multiple message signals are transmitted simultaneously over a communication channel by allocating different carrier frequencies to each signal.
Each signal modulates its own carrier → modulated signals are added → transmitted together → separated at the receiver using band-pass filters or carrier synchronization.

## ALGORITHM
1. Start Scilab.
2. Define simulation parameters:
- Time vector
- Carrier frequencies
- Amplitude values
3. Generate two or more message signals (e.g., sine waves).
4. Generate carrier signals corresponding to each message.
5. Modulate each message using
<img width="314" height="50" alt="image" src="https://github.com/user-attachments/assets/bb6f390f-b7e8-464a-aa09-96d82157c5e0" />
6. Add all modulated signals to obtain FDM signal.
7. Plot:
- Message signals
- Carrier signals
- Individual modulated signals
- Final FDM signal
8. Multiply FDM signal with each respective carrier.
9. Apply a Low-Pass Filter (LPF) to retrieve the baseband message.
10. Plot the recovered signals.
11. End.
  
## CODE
```
Fs = 50000;
t = 0:1/Fs:0.02;

m1 = 0.3 * sin(2*%pi*120*t);
m2 = 0.6 * sin(2*%pi*220*t);
m3 = 0.9 * sin(2*%pi*320*t);
m4 = 1.2 * sin(2*%pi*420*t);
m5 = 1.5 * sin(2*%pi*520*t);
m6 = 1.8 * sin(2*%pi*620*t);

c1 = 4000; 
c2 = 8000; 
c3 = 12000; 
c4 = 16000; 
c5 = 20000; 
c6 = 24000;

carrier1 = cos(2*%pi*c1*t);
carrier2 = cos(2*%pi*c2*t);
carrier3 = cos(2*%pi*c3*t);
carrier4 = cos(2*%pi*c4*t);
carrier5 = cos(2*%pi*c5*t);
carrier6 = cos(2*%pi*c6*t);

s1 = m1 .* carrier1;
s2 = m2 .* carrier2;
s3 = m3 .* carrier3;
s4 = m4 .* carrier4;
s5 = m5 .* carrier5;
s6 = m6 .* carrier6;

s_total = s1 + s2 + s3 + s4 + s5 + s6;

r1 = s_total .* carrier1;
r2 = s_total .* carrier2;
r3 = s_total .* carrier3;
r4 = s_total .* carrier4;
r5 = s_total .* carrier5;
r6 = s_total .* carrier6;

function y = ideal_lowpass_fft(x, Fs, fc)
    N = length(x);
    X = fft(x);
    f = Fs*(0:N-1)/N;
    mask = (f <= fc) | (f >= Fs-fc);
    Y = X .* mask;
    y = real(ifft(Y));
endfunction

fc = 1000; 

dm1 = ideal_lowpass_fft(r1, Fs, fc);
dm2 = ideal_lowpass_fft(r2, Fs, fc);
dm3 = ideal_lowpass_fft(r3, Fs, fc);
dm4 = ideal_lowpass_fft(r4, Fs, fc);
dm5 = ideal_lowpass_fft(r5, Fs, fc);
dm6 = ideal_lowpass_fft(r6, Fs, fc);

figure(1);
subplot(3,2,1); plot(t,m1); title("Message Signal 1");
subplot(3,2,2); plot(t,m2); title("Message Signal 2");
subplot(3,2,3); plot(t,m3); title("Message Signal 3");
subplot(3,2,4); plot(t,m4); title("Message Signal 4");
subplot(3,2,5); plot(t,m5); title("Message Signal 5");
subplot(3,2,6); plot(t,m6); title("Message Signal 6");

figure(2);
plot(t, s_total); title("Multiplexed FDM Signal");
figure(3);

subplot(3,2,1); plot(t,dm1); title("Recovered Signal 1");
subplot(3,2,2); plot(t,dm2); title("Recovered Signal 2");
subplot(3,2,3); plot(t,dm3); title("Recovered Signal 3");
subplot(3,2,4); plot(t,dm4); title("Recovered Signal 4");
subplot(3,2,5); plot(t,dm5); title("Recovered Signal 5");
subplot(3,2,6); plot(t,dm6); title("Recovered Signal 6");

```
## OUTPUT

<img width="755" height="724" alt="image" src="https://github.com/user-attachments/assets/2648d2f2-2f84-4d99-abca-10a2e6ae7897" />

<img width="757" height="678" alt="image" src="https://github.com/user-attachments/assets/b86114d8-3415-489f-ab2d-88adfc96a08c" />

<img width="757" height="723" alt="image" src="https://github.com/user-attachments/assets/df6fe904-7c29-4fbe-ac8f-d364fbbf3258" />




## TABULATION

![WhatsApp Image 2025-11-29 at 14 05 54_11a81a03](https://github.com/user-attachments/assets/717815fc-8247-464a-9537-e09a0bd8226b)
![WhatsApp Image 2025-11-29 at 14 05 54_6c6784aa](https://github.com/user-attachments/assets/71672f8c-004c-4597-89b2-c73bbcc29996)


## RESULT
Frequency Division Multiplexing (FDM) using Scilab and observe the multiplexing and demultiplexing of multiple message signals transmitted over different carrier frequencies is stimulated.


