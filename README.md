# EXPT-6-Simulation-of-Multirate-DSP-using-Decimation-and-Interpolation

# AIM: 

# To perform and verify Multirate-DSP-using-Decimation-and-Interpolation.

# APPARATUS REQUIRED: 
PC installed with SCILAB. 

# PROGRAM: 
clc;
clear;
clf;

N = 102;
M = 2;
n = 1:N;

x = sin(2 * %pi * (n - 1) / 32);
y = x(1:M:length(x));

subplot(2, 1, 1);
plot2d3(n, x);
title('original singal');
a1 = gca();
a1.data_bounds = [0, -1; 120, 1];

subplot(2, 1, 2);
plot2d3(1:length(y), y);
title('Downsampled Signal by a factor of M');
a2 = gca();
a2.data_bounds = [0, -1; 120, 1];




# OUTPUT: 
<img width="702" height="1280" alt="image" src="https://github.com/user-attachments/assets/e742a177-75f9-46ac-aaf3-bb29a9e48a64" />


# RESULT: 
Thus the Multirate-DSP-using-Decimation-and-Interpolation using python was performed and verified.
