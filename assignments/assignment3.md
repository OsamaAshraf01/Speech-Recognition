# Assignment 3

Reading: J&M 3rd ed., Ch. 15 (*Phonetics* — windowing, DFT, mel filterbank and log, MFCC; review acoustic phonetics from last week).

Build the spectral front-end pipeline from Lecture 3 (use $f_s = 16\text{ kHz}$, $L = 400$ samples / 25 ms, $H = 160$ samples / 10 ms, $N = 512$ FFT points, $M = 80$ mel channels):

1. Frame and window a recording yourself (NumPy only): check the frame count against $T = 1 + \lfloor (N_{\text{tot}} - L)/H \rfloor$.
2. Compute the DFT per frame and compare with `librosa.stft`. Note that `librosa.stft` returns shape `(bins, frames)` and center-pads by default, so pass `center=False`, `n_fft=512`, `win_length=400`, `hop_length=160`.
3. Mel filterbank: build the $M = 80$ triangular filters using the HTK mel formula from Lecture 3 ($\text{mel}(f) = 1127\ln(1 + f/700)$), apply them to $|X[m,k]|^2$, and take the log. If you cross-check against `librosa.filters.mel`, pass `htk=True, norm=None` (otherwise `librosa` defaults to Slaney mel scaling and area normalization, which gives different amplitudes).
4. MFCC: apply the DCT (`scipy.fft.dct(..., type=2, norm="ortho")`) to your log-mel frames, keep 13 coefficients, and compute Δ and ΔΔ using the formula from Lecture 3 (39 features per frame).
5. Explore: vary the window length (e.g., 5 ms, 25 ms, 100 ms) and the window type (rectangular vs. Hamming/Hann) and describe what changes in the spectrogram.
