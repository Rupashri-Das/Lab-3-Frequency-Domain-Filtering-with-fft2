# Lab 3: Frequency-Domain Filtering with fft2

**Course:** Mathematical Algorithms 
**Student:** Rupashri Das  
**Date:** 29 October 2025  

## Overview

This lab explores frequency-domain filtering using the 2D Fast Fourier Transform (`fft2`). The main objectives are:

- To analyze the magnitude spectrum of an image.
- To implement Ideal and Gaussian low-pass filters and examine their effects.
- To understand the Gibbs phenomenon caused by hard cutoff filters.
- To apply high-pass filtering as the complement of a Gaussian low-pass filter.
- To compare Gaussian filtering in the spatial and frequency domains.


## Tasks and Results

### 1. Magnitude Spectrum (Log-Scale)
The image was converted to grayscale, and the 2D Fourier transform was applied.  
`fftshift` was used to center the zero-frequency components, and the log-magnitude spectrum was visualized to analyze frequency content.

**Observation:** The magnitude spectrum shows the distribution of spatial frequencies, with higher intensity in the low-frequency components.


### 2. Ideal and Gaussian Low-Pass Filters
- **Ideal Low-Pass Filter (LPF):** Circular cutoff radius `D0 = 40`.  
- **Gaussian LPF:** Standard deviation `sigma = 20`.  

**Observation:**  
- The Ideal LPF introduces ringing artifacts (Gibbs phenomenon) due to sharp cutoff.  
- The Gaussian LPF produces a smooth blur without ringing.


### 3. Frequency-Domain Filtering
The filters were applied in the frequency domain using `ifft2` and `ifftshift`.  
**Observation:** The Ideal LPF shows noticeable ringing around edges, while the Gaussian LPF preserves smooth transitions.


### 4. High-Pass Filtering
The Gaussian high-pass filter was created as the complement of the Gaussian low-pass filter.  
**Observation:** High-pass filtering enhances edges and details while suppressing low-frequency background information.


### 5. Spatial vs Frequency-Domain Gaussian LP
A Gaussian filter was implemented in the spatial domain using `imfilter` and compared with the frequency-domain Gaussian LPF.  
**Observation:** Both methods produce closely matching results, confirming the convolution theorem (spatial convolution ↔ frequency multiplication).


### 6. Reflections

1. **Why does the Ideal LPF cause ringing (Gibbs phenomenon)?**  
   - The abrupt cutoff in the frequency domain introduces oscillations in the spatial domain.

2. **What does `fftshift` do visually?**  
   - It moves the zero-frequency component to the center of the spectrum, making it easier to interpret low and high-frequency regions.

3. **When is frequency-domain filtering computationally preferable?**  
   - For large images or large convolution kernels, frequency-domain filtering reduces computation compared to direct spatial convolution.


## Conclusion

This lab demonstrates the principles of frequency-domain filtering, highlighting differences between Ideal and Gaussian filters, and showing that frequency-domain Gaussian filtering closely matches spatial-domain results. The results reinforce understanding of the convolution theorem and practical implications like the Gibbs phenomenon.
