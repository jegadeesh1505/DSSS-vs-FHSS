## MATLAB Code to Compare DSSS and FHSS Systems

### Introduction

**DSSS (Direct Sequence Spread Spectrum)** and **FHSS (Frequency Hopping Spread Spectrum)** are spread spectrum techniques used in wireless communication systems to improve resistance against interference, noise, and jamming.

* **DSSS:** Spreads the signal using a high-rate pseudo-noise (PN) sequence.
* **FHSS:** Rapidly changes the carrier frequency according to a hopping sequence.

The following MATLAB program compares DSSS and FHSS systems by generating transmitted and received signals and displaying their waveforms.

---

## MATLAB Program

```matlab
clc;
clear;
close all;

%% Input Binary Data
data = [1 0 1 1 0 0 1];
N = length(data);

%% ---------------- DSSS SYSTEM ---------------- %%
disp('DSSS SYSTEM');

% PN sequence
pn = [1 -1 1 -1 1 -1 1];

% Convert binary data to bipolar
bipolar_data = 2*data - 1;

% DSSS spreading
dsss_signal = [];

for i = 1:N
    spread = bipolar_data(i) * pn;
    dsss_signal = [dsss_signal spread];
end

% Time axis
t1 = 1:length(dsss_signal);

%% ---------------- FHSS SYSTEM ---------------- %%
disp('FHSS SYSTEM');

% Parameters
fs = 1000;          % Sampling frequency
Tb = 1;             % Bit duration
t = 0:1/fs:Tb-1/fs;

% Carrier frequencies for hopping
freqs = [50 100 150 200];

fhss_signal = [];

for i = 1:N
    
    % Random hopping frequency
    f = freqs(randi(length(freqs)));
    
    % Carrier signal
    carrier = cos(2*pi*f*t);
    
    % Modulate data
    if data(i) == 1
        bit_signal = carrier;
    else
        bit_signal = -carrier;
    end
    
    fhss_signal = [fhss_signal bit_signal];
end

t2 = 1:length(fhss_signal);

%% ---------------- PLOTS ---------------- %%

figure;

subplot(3,1,1);
stem(data,'filled');
title('Original Binary Data');
xlabel('Bit Index');
ylabel('Amplitude');

subplot(3,1,2);
plot(t1,dsss_signal,'LineWidth',1.5);
title('DSSS Spread Signal');
xlabel('Samples');
ylabel('Amplitude');
grid on;

subplot(3,1,3);
plot(t2,fhss_signal,'LineWidth',1.5);
title('FHSS Signal');
xlabel('Samples');
ylabel('Amplitude');
grid on;

%% ---------------- PERFORMANCE COMPARISON ---------------- %%
disp(' ');
disp('Comparison of DSSS and FHSS');
disp('-----------------------------------');
disp('1. DSSS has better resistance to noise.');
disp('2. FHSS provides better security against jamming.');
disp('3. DSSS requires wider bandwidth.');
disp('4. FHSS is simpler to synchronize.');
```

## Output

<img width="638" height="394" alt="image" src="https://github.com/user-attachments/assets/8874637d-80df-47b2-8842-83a59aded2ce" />

## Comparison Between DSSS and FHSS

| Parameter          | DSSS                  | FHSS              |
| ------------------ | --------------------- | ----------------- |
| Spreading Method   | PN sequence spreading | Frequency hopping |
| Bandwidth          | Wide                  | Moderate          |
| Noise Immunity     | High                  | Medium            |
| Jamming Resistance | Medium                | High              |
| Synchronization    | Complex               | Easier            |
| Applications       | CDMA, GPS             | Bluetooth         |

## Advantages of DSSS
* High resistance to noise and interference
* Better signal security and privacy
* Supports multiple users simultaneously
* Good performance in multipath fading environments
* Difficult to intercept without PN sequence

## Applications of DSSS
* CDMA mobile communication systems
* GPS navigation systems
* Wi-Fi (IEEE 802.11b)
* Military secure communications
* Satellite communication systems

## Advantages of FHSS
* Excellent resistance to jamming
* Improved communication security
* Lower interference with other systems
* Efficient spectrum utilization
* Simpler implementation compared to DSSS
  
## Applications of FHSS
* Bluetooth communication
* Military radio systems
* Wireless sensor networks
* Industrial wireless communication
* Cordless telephones

