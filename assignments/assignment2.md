# Assignment 2

Reading: J&M 3rd ed., Ch. 15 (*Phonetics* — acoustic phonetics, sampling, formants, and spectrograms; note that chapter numbers shift across drafts, so match by title).

Use your **short sentence recording (Clip B, 2–3 s)** from Assignment 1.

> **Starter hints:** `librosa.load(path, sr=16000)` loads audio as float values in `[-1, 1]`; `librosa.feature.rms` computes short-time intensity; `librosa.pyin` tracks F0 (returning `NaN` on unvoiced frames); `librosa.resample` changes sampling rate. To simulate $b$-bit quantization cleanly without breaking WAV/ASR readers, quantize the normalized float signal in NumPy (`levels = 2**(b - 1) - 1; y_q = np.round(y * levels) / levels`) and save it back as standard 16-bit WAV with `soundfile.write`.

1. Write a Python program that loads your sentence and plots, aligned on the same time axis: the waveform, short-time (RMS) intensity, and an F0 contour. Mark which regions are voiced and which are unvoiced.

2. Pick 2–3 vowels from your sentence. For each, measure F1 and F2 using [Praat](https://www.fon.hum.uva.nl/praat/) (`Formant → Show formants`) or the browser-based [WASP](https://www.speechandhearing.net/laboratory/wasp/) tool (`librosa` has no built-in formant tracker).

3. Generate a spectrogram of your short sentence and hand-annotate it: mark formant bands (F1/F2), consonant bursts, and silence.

4. Starting from your 16 kHz recording, downsample it to 8 kHz and 4 kHz, and separately requantize the 16 kHz recording to 8-bit and 4-bit (using the NumPy quantization hint above). Re-run each degraded version through the same ASR system you used in Assignment 1, and recompute WER for each.

5. Make two graphs. One shows WER at each sampling rate (16k, 8k, 4k). The other shows WER at each bit depth (16-bit, 8-bit, 4-bit). Listen to each degraded recording yourself. Find the point where you first notice it sounds worse. Look at your WER graph. Find the point where WER jumps up a lot, not just a little. Compare the two points. Ask: does the recording start sounding bad at the same place where the ASR system starts failing? Or does one happen before the other?
