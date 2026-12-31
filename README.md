# Speech Recognition — Core Curriculum

Educational material covering modern and classical Speech Recognition (ASR) and Neural Audio Codecs: from acoustic signal foundations and GMM-HMM alignment to CTC, Conformer encoders, Transducers, weak supervision (Whisper), and Residual Vector Quantization (EnCodec).

---

## Repository Structure

- `lectures/` — Slide decks (`lecture1.md`–`lecture11.md`), worked problem walkthroughs (`midterm-review.md`), and referenced figures (`lectures/images/`).
- `lectures/public/` — Standalone interactive HTML labs that run directly in the browser.
- `assignments/` — Hands-on coding exercises and numerical verification problems (`assignment1.md`–`assignment7.md`).

---

## Core Learning Objectives

1. **Analyze Speech Signals** — Explain the mathematical foundations of digital audio, including sampling, quantization, and transforming signals from the time domain to the frequency domain.
2. **Extract Acoustic Features** — Implement and evaluate feature extraction pipelines, specifically log-mel spectrograms and Mel-Frequency Cepstral Coefficients (MFCCs).
3. **Model Temporal Sequences** — Apply dynamic programming over sequences (Forward and Viterbi algorithms) to align audio with text, using GMM-HMM systems as the classical case.
4. **Build Neural ASR Systems** — Design and analyze modern End-to-End speech recognition architectures, including Connectionist Temporal Classification (CTC), Transducers, Conformer encoders, and Attention Encoder-Decoder models (Whisper).
5. **Understand Neural Audio Codecs** — Explain vector quantization, the straight-through estimator, residual vector quantization (RVQ), and EnCodec's training losses.
6. **Evaluate Speech Systems** — Measure ASR quality (WER/CER, normalization pitfalls, subgroup breakdowns) and analyze accuracy-latency trade-offs and model failure modes.

---

## Curriculum

| # | Topic | Core Concepts | Key Reading / Paper | Lecture | Exercises |
|---|---|---|---|---|---|
| 1 | Intro to Speech Systems | ASR/TTS/Speech LM, waveform vs. text rate mismatch, sequence transduction, WER/CER and their pitfalls | [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) | [Lecture 1](lectures/lecture1.md) | [Assignment 1](assignments/assignment1.md) |
| 2 | Acoustic Foundations | Syllables, vowels vs. consonants, waveform, amplitude, frequency, sampling, Nyquist & aliasing, quantization, framing, F0, source-filter model, formants (F1/F2), spectrogram | J&M 3rd ed., Ch. 16.1–16.2 | [Lecture 2](lectures/lecture2.md) | [Assignment 2](assignments/assignment2.md) |
| 3 | Spectral Front End | DFT/FFT, framing & windowing (Hamming/Hann), spectral leakage, STFT, time-frequency trade-off, mel filterbank, log-mel, MFCC + Δ/ΔΔ | J&M 3rd ed., Ch. 15.5.2–15.6 | [Lecture 3](lectures/lecture3.md) | [Assignment 3](assignments/assignment3.md) |
| 4 | Alignment & HMMs | The alignment problem, counting alignments, Markov chains to HMMs $\lambda = (\pi, A, B)$, Forward algorithm, log-domain underflow | [Rabiner (1989)](https://ieeexplore.ieee.org/document/18626) | [Lecture 4](lectures/lecture4.md) | [Assignment 4](assignments/assignment4.md) |
| 5 | Viterbi & GMMs | Viterbi algorithm & backpointers, Sum vs. Max, forced alignment, Gaussians & Gaussian Mixture Models (GMMs) | [Rabiner (1989)](https://ieeexplore.ieee.org/document/18626) | [Lecture 5](lectures/lecture5.md) | [Assignment 5](assignments/assignment5.md) |
| 6 | HMMs & GMMs by Hand | Step-by-step Forward/Viterbi trellises, k-means, EM (E-step/M-step), diagonal covariance, GMM-HMM training, hybrid DNN-HMM bridge | [Rabiner (1989)](https://ieeexplore.ieee.org/document/18626) | [Lecture 6](lectures/lecture6.md) | [Assignment 6](assignments/assignment6.md) |
| — | Worked Examples | Alignment counting, HMM path scoring, Viterbi decoding, greedy trap, and common conceptual pitfalls | — | [Worked Review](lectures/midterm-review.md) | — |
| 7 | CTC | Blank symbol $\varepsilon$, collapse rule $\mathcal{B}$, summing over alignments, CTC forward recursion, greedy vs. prefix beam search, shallow LM fusion | [Graves et al. (2006)](https://www.cs.toronto.edu/~graves/icml_2006.pdf); [Hannun (2017)](https://distill.pub/2017/ctc/) | [Lecture 7](lectures/lecture7.md) | [Assignment 7](assignments/assignment7.md) |
| 8 | Encoders & Conformer | Local vs. global time scales, subsampling and $T \ge U + R$, CNN vs. BiLSTM vs. Transformer, Conformer block, relative positional encoding, ablations | [Gulati et al. (2020)](https://arxiv.org/abs/2005.08100); [Rekesh et al. (2023)](https://arxiv.org/abs/2305.05084) | [Lecture 8](lectures/lecture8.md) | — |
| 9 | Transducer & Whisper | Causal/chunked streaming masks, RNN-Transducer (encoder + prediction + joint), weak supervision at scale, Whisper data filtering, multitask tokens, hallucinations & 30 s windowing | [Graves (2012)](https://arxiv.org/abs/1211.3711); [Radford et al. (2023)](https://arxiv.org/abs/2212.04356) | [Lecture 9](lectures/lecture9.md) | — |
| 10 | Course Recap | End-to-end synthesis connecting Foundations → HMM/GMM → CTC → Encoders & Transducers | — | [Lecture 10](lectures/lecture10.md) | — |
| 11 | Neural Audio Codecs | Bit rate vs. fidelity, EnCodec encoder-decoder, Vector Quantization, Straight-Through Estimator, Residual VQ (RVQ), multi-scale spectral & adversarial losses | [Défossez et al. (2022)](https://arxiv.org/abs/2210.13438); [van den Oord et al. (2017)](https://arxiv.org/abs/1711.00937) | [Lecture 11](lectures/lecture11.md) | — |

---

## Interactive Labs

Open these standalone HTML files directly in a browser for live demonstrations:

- [Spectrogram Compare](lectures/public/spectrogram.html) — Record or load two utterances on a shared time axis (16 kHz, 25 ms Hann window, 10 ms hop) and mark phone boundaries (used in Lecture 4).
- [Trellis Lab](lectures/public/trellis.html) — Interactive Forward vs. Viterbi trellis visualizer and Sum-vs-Max comparison tool (used in Lectures 5–6).
- [CTC Lab](lectures/public/ctc.html) — Interactive CTC path collapse, forward lattice, and greedy vs. summed decoding explorer (used in Lecture 7).

---

## References & Tools

- [Speech and Language Processing (3rd ed. draft), Jurafsky & Martin](https://web.stanford.edu/~jurafsky/slp3/)
- [HuggingFace Audio Course](https://huggingface.co/learn/audio-course)
- [Audio Signal Processing for ML, by Valerio Velardo](https://www.youtube.com/playlist?list=PL-wATfeyAMNqIee7cH3q1bh4QJFAaeNv0)
- [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard)
- Tools & Libraries: [librosa](https://librosa.org/doc/latest/index.html), [torchaudio](https://docs.pytorch.org/audio/stable/index.html), [HuggingFace Transformers](https://github.com/huggingface/transformers), [PEFT](https://github.com/huggingface/peft), [WASP](https://www.speechandhearing.net/laboratory/wasp/), [Montreal Forced Aligner](https://montreal-forced-aligner.readthedocs.io)
