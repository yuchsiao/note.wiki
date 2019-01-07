# MFCC

MFCC stands for Mel Frequency Cepstrum Coefficient. 
It can be broken down into the following steps

## Spectrogram

Spectrogram is a set of frequency responses (via DFT) in log scale (power spectrum) that DFT is performed on a short time segment, usually 25 ms.
(Some versions even use overlapping segments, e.g., every 10 ms with a time span 25 ms for each.) 
After DFT for every time segment, the power spectrum over frequency is laid vertically in a chart, 
while the time segment is plotted horizontally. 
The resulting spectrogram chart is then a frequency-time chart.


## Mel frequency filters

Mel frequency filters are commonly referred to bio-inspired filter banks that are designed for capturing human ear perception behaviors. 
The human sensors are not linear or not uniform in the frequency domain, hence the design of Mel filters.
Mel filters are a set of semi-log (?) overlapping triangular filters, usually 26 filters in total.


## Cepstrum

Ceptrum is the envelope (i.e., the low frequency part) of the power spectrum. 
It is known that the low frequency envelope of power spectrum is associated human speech recognition.
It is computed by `IDFT(low-pass(DFT(power spectrum)))`.


## Coefficients 

The cofficients of ceptrum (usually 13 coefficients).


## Overall 

MFCC is obtained by 

1. Compute the spectrogram of the time sequence.
2. For each frame, compute the ceptrum.
3. Pass the ceptrum to the Mel filter bank
3. Take the coefficients

## Ref

* [Speech Processing for Machine Learning: Filter banks, Mel-Frequency Cepstral Coefficients (MFCCs) and What's In-Between](https://haythamfayek.com/2016/04/21/speech-processing-for-machine-learning.html)
* [Ceptral Analysis](http://research.cs.tamu.edu/prism/lectures/sp/l9.pdf)
* [Deep Neural Network acoustic models for ASR](https://tspace.library.utoronto.ca/bitstream/1807/44123/1/Mohamed_Abdel-rahman_201406_PhD_thesis.pdf)


# EM algorithm

## For HMM

It is often referred to as the Baum-Welch algorithm.

## For GMM

See [Gaussian Mixture Model (GMM)
using Expectation Maximization
(EM) Technique](http://www.cse.iitm.ac.in/~vplab/courses/DVP/PDF/gmm.pdf)