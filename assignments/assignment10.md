# Assignment 10

### Reading

[Défossez et al. (2022), _High Fidelity Neural Audio Compression (EnCodec)_](https://arxiv.org/abs/2210.13438), Section 3; [van den Oord et al. (2017), _VQ-VAE_](https://arxiv.org/abs/1711.00937), Section 3.

### Implementation

Use `facebook/encodec_24khz` via HuggingFace `transformers` (`pip install transformers soundfile librosa`).

1. **Token shapes and bit rate.** Load your short Arabic sentence from Assignment 1, resample it to 24 kHz, and encode it with `EncodecModel.from_pretrained("facebook/encodec_24khz")` at `bandwidth=6.0` (kbps).
   - Print the shape of the discrete `audio_codes` tensor and verify that it matches the formula from Lecture 10: frame rate $24000 / 320 = 75\text{ Hz}$, $K = 8$ RVQ codebooks at 6 kbps, and integer entries in $[0, 1023]$ ($\log_2 1024 = 10$ bits each).
   - Compare the size in bits per second against raw 24 kHz / 16-bit PCM audio.

2. **Bit rate vs. fidelity — and ASR accuracy.** Encode and decode the same clip at `bandwidth = 1.5, 3.0, 6.0, 12.0` kbps (corresponding to $K = 2, 4, 8, 16$ RVQ codebooks).
   - Plot the log-mel spectrogram of the original clip alongside the 1.5 kbps and 6.0 kbps reconstructions. Which frequency regions degrade first at 1.5 kbps?
   - Listen to each reconstruction and note where artifacts become noticeable.
   - Resample each decoded clip to 16 kHz and run it through `openai/whisper-small` (from Assignment 9). Plot WER (or CER) against bit rate and compare with the sampling-rate / bit-depth degradation curve you found in Assignment 2.
