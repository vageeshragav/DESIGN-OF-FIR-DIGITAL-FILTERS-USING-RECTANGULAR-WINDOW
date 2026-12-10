# EXP 4: DESIGN OF FIR DIGITAL FILTERS USING RECTANGULAR WINDOW

## AIM

To design and analyze FIR digital filters using the Rectangular Window method in Scilab and obtain the frequency responses of Low Pass, High Pass, Band Pass and Band Stop filters.

## SOFTWARE REQUIRED

- Scilab 6.1.1
- Computer or Laptop

## THEORY

A Finite Impulse Response (FIR) filter is a digital filter whose impulse response has a finite duration.

The Rectangular Window method is a windowing technique used to design FIR digital filters. It truncates the ideal impulse response to a finite number of samples using a rectangular window.

The rectangular window is defined as:

\[
w(n)=
\begin{cases}
1, & 0\leq n\leq N-1\\
0, & \text{otherwise}
\end{cases}
\]

The FIR filter impulse response is:

\[
h(n)=h_d(n)\times w(n)
\]

Where:

- \(h(n)\) = Actual impulse response
- \(h_d(n)\) = Ideal impulse response
- \(w(n)\) = Rectangular window

### TYPES OF FIR FILTERS

1. **Low Pass Filter (LPF):** Allows low-frequency signals and attenuates high-frequency signals.
2. **High Pass Filter (HPF):** Allows high-frequency signals and attenuates low-frequency signals.
3. **Band Pass Filter (BPF):** Allows signals within a specified frequency range.
4. **Band Stop Filter (BSF):** Rejects signals within a specified frequency range.

## DESIGN SPECIFICATIONS

| Parameter | Value |
|---|---|
| Filter type | FIR |
| Window type | Rectangular |
| Filter order parameter (N) | 21 |
| Sampling frequency | 1000 Hz |
| LPF cut-off frequency | 100 Hz |
| HPF cut-off frequency | 100 Hz |
| BPF lower cut-off | 100 Hz |
| BPF upper cut-off | 300 Hz |
| BSF lower cut-off | 100 Hz |
| BSF upper cut-off | 300 Hz |

## PROGRAM 1: LOW PASS FIR FILTER (LPF)

```scilab
clc;
clear;
close;

// FIR LOW PASS FILTER USING RECTANGULAR WINDOW

N = 21;
Fs = 1000;
Fc = 100;

Wn = Fc/(Fs/2);

h = wfir("lp",N,Wn,"re",[0 0]);

disp("LPF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR Low Pass Filter - Rectangular Window");
xgrid();
```

## PROGRAM 2: HIGH PASS FIR FILTER (HPF)

```scilab
clc;
clear;
close;

// FIR HIGH PASS FILTER USING RECTANGULAR WINDOW

N = 21;
Fs = 1000;
Fc = 100;

Wn = Fc/(Fs/2);

h = wfir("hp",N,Wn,"re",[0 0]);

disp("HPF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR High Pass Filter - Rectangular Window");
xgrid();
```

## PROGRAM 3: BAND PASS FIR FILTER (BPF)

```scilab
clc;
clear;
close;

// FIR BAND PASS FILTER USING RECTANGULAR WINDOW

N = 21;
Fs = 1000;
Fc1 = 100;
Fc2 = 300;

Wn = [Fc1/(Fs/2) Fc2/(Fs/2)];

h = wfir("bp",N,Wn,"re",[0 0]);

disp("BPF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR Band Pass Filter - Rectangular Window");
xgrid();
```

## PROGRAM 4: BAND STOP FIR FILTER (BSF)

```scilab
clc;
clear;
close;

// FIR BAND STOP FILTER USING RECTANGULAR WINDOW

N = 21;
Fs = 1000;
Fc1 = 100;
Fc2 = 300;

Wn = [Fc1/(Fs/2) Fc2/(Fs/2)];

h = wfir("sb",N,Wn,"re",[0 0]);

disp("BSF Filter Coefficients:");
disp(h);

[H,f] = frmag(h,512);

Hdb = 20*log10(abs(H)+%eps);

plot(f*Fs/2,Hdb);
xlabel("Frequency (Hz)");
ylabel("Magnitude (dB)");
title("FIR Band Stop Filter - Rectangular Window");
xgrid();
```

## EXPECTED OUTPUTS

| Filter | Expected frequency response |
|---|---|
| LPF | Passes frequencies below 100 Hz |
<img width="1535" height="801" alt="image" src="https://github.com/user-attachments/assets/3355ad7b-8bd1-46ac-9ff0-80460e8a5b6a" />

| HPF | Passes frequencies above 100 Hz |
<img width="1535" height="807" alt="image" src="https://github.com/user-attachments/assets/a4feaf20-4e49-4934-8e91-d8301cd74840" />

| BPF | Passes frequencies between 100 Hz and 300 Hz |
<img width="1535" height="812" alt="image" src="https://github.com/user-attachments/assets/1cfe9cde-714d-4741-83e9-9d458ce84983" />

| BSF | Rejects frequencies between 100 Hz and 300 Hz |
<img width="1535" height="812" alt="image" src="https://github.com/user-attachments/assets/d2a81972-9a1c-4494-8809-befad55c629f" />


The Scilab output displays the filter coefficients and the magnitude response in decibels.

## ADVANTAGES

- Simple design and implementation.
- Easy to calculate filter coefficients.
- Linear phase response can be achieved with symmetric coefficients.
- Suitable for basic digital signal processing applications.

## DISADVANTAGES

- High side lobes.
- Spectral leakage.
- Poor stopband attenuation compared with some other window functions.

## RESULT

Thus, FIR digital Low Pass, High Pass, Band Pass and Band Stop filters were designed using the Rectangular Window method in Scilab, and their frequency responses were obtained successfully.

