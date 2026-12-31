# Speech Recognition — Core Curriculum

Educational material covering modern and classical Speech Recognition (ASR) and Neural Audio Codecs: from acoustic signal foundations and GMM-HMM alignment to CTC, Conformer encoders, Transducers, self-supervised and weak supervision (wav2vec 2.0, HuBERT, Whisper), and Residual Vector Quantization (EnCodec).

---

## Prerequisites & Getting Started

No prior background in speech processing or linguistics is assumed. To follow the full sequence comfortably:

- **Lectures 1–6 (Foundations & Classical ASR)**: comfort with Python and NumPy (`librosa`, `scipy`, `scikit-learn`), basic probability (conditional probability, Bayes' rule, Gaussians), and reading simple summations and complex exponentials (introduced intuitively in Lecture 3).
- **Lectures 7–10 (Neural ASR & Audio Codecs)**: introductory Deep Learning familiarity (backpropagation, softmax/cross-entropy, CNNs, RNNs/LSTMs, and Transformers/self-attention) and basic PyTorch / HuggingFace `transformers`.
- **Textbook note**: readings from *Speech and Language Processing (3rd ed. draft)* by Jurafsky & Martin (J&M) cite chapter titles alongside numbers (*Ch. 15: Phonetics*, *Appendix A: Hidden Markov Models*), because draft chapter numbers occasionally shift between revisions.

---

## Repository Structure

- `lectures/` — Slide decks (`lecture1.md`–`lecture11.md`), worked problem walkthroughs (`midterm-review.md`), and referenced figures (`lectures/images/`).
- `lectures/public/` — Standalone interactive HTML labs that run directly in the browser.
- `assignments/` — Hands-on coding exercises and numerical verification problems (`assignment1.md`–`assignment10.md`).

---

## Core Learning Objectives

1. **Analyze Speech Signals** — Explain the mathematical foundations of digital audio, including sampling, quantization, phones/phonemes, and transforming signals from the time domain to the frequency domain.
2. **Extract Acoustic Features** — Implement and evaluate feature extraction pipelines, specifically log-mel spectrograms and Mel-Frequency Cepstral Coefficients (MFCCs + Δ/ΔΔ).
3. **Model Temporal Sequences** — Apply Bayes' rule, dynamic programming over sequences (Forward and Viterbi algorithms), and beam search to align and decode audio with text, using GMM-HMM systems as the classical case.
4. **Build Neural ASR Systems** — Design, evaluate, and analyze modern End-to-End speech recognition architectures, including Connectionist Temporal Classification (CTC), Conformer encoders, Transducers, self-supervised encoders (wav2vec 2.0 / HuBERT), and Attention Encoder-Decoder models (Whisper).
5. **Understand Neural Audio Codecs** — Explain vector quantization, the straight-through estimator, residual vector quantization (RVQ), and EnCodec's training losses — and how discrete audio tokens bridge ASR, TTS, and Speech LMs.
6. **Evaluate Speech Systems** — Measure ASR quality (WER/CER, normalization pitfalls, subgroup breakdowns) and analyze accuracy-latency trade-offs and model failure modes.

---

## Curriculum

| # | Topic | Core Concepts | Key Reading / Paper | Lecture | Exercises |
|---|---|---|---|---|---|
| 1 | Intro to Speech Systems | ASR/TTS/Speech LM, waveform vs. text rate mismatch, sequence transduction, WER/CER and their pitfalls | [Open ASR Leaderboard](https://huggingface.co/spaces/hf-audio/open_asr_leaderboard) | [Lecture 1](lectures/lecture1.md) | [Assignment 1](assignments/assignment1.md) |
| 2 | Acoustic Foundations | Syllables, vowels vs. consonants, phones/phonemes & IPA, waveform, amplitude, frequency, sampling, Nyquist & aliasing, quantization, framing, F0, source-filter model, formants (F1/F2), spectrogram | J&M 3rd ed., Ch. 15 (*Phonetics*) | [Lecture 2](lectures/lecture2.md) | [Assignment 2](assignments/assignment2.md) |
| 3 | Spectral Front End | DFT/FFT, bin frequencies, framing & windowing (Hamming/Hann), spectral leakage, STFT, time-frequency trade-off, mel filterbank, log-mel, MFCC + Δ/ΔΔ | J&M 3rd ed., Ch. 15 (*Phonetics*: DFT, mel, MFCC) | [Lecture 3](lectures/lecture3.md) | [Assignment 3](assignments/assignment3.md) |
| 4 | Alignment & HMMs | The alignment problem, counting alignments, Markov chains to HMMs $\lambda = (\pi, A, B)$, Forward algorithm, log-domain underflow, Bayes' rule & pronunciation lexicons | [Rabiner (1989)](https://ieeexplore.ieee.org/document/18626); J&M Appendix A | [Lecture 4](lectures/lecture4.md) | [Assignment 4](assignments/assignment4.md) |
| 5 | Viterbi & GMMs | Viterbi algorithm & backpointers, Sum vs. Max, forced alignment, Gaussians & motivating Gaussian Mixture Models (GMMs) | [Rabiner (1989)](https://ieeexplore.ieee.org/document/18626); J&M Appendix A | [Lecture 5](lectures/lecture5.md) | [Assignment 5](assignments/assignment5.md) |
| 6 | HMMs & GMMs by Hand | Step-by-step Forward/Viterbi trellises, k-means, EM (E-step/M-step), diagonal covariance, GMM-HMM training, continuous beam search decoding, hybrid DNN-HMM bridge | [Rabiner (1989)](https://ieeexplore.ieee.org/document/18626) | [Lecture 6](lectures/lecture6.md) | [Assignment 6](assignments/assignment6.md) |
| — | Worked Examples | Alignment counting, HMM path scoring, Viterbi decoding, greedy trap, and common conceptual pitfalls | — | [Worked Review](lectures/midterm-review.md) | — |
| 7 | CTC | Blank symbol $\varepsilon$, collapse rule $\mathcal{B}$, summing over alignments, CTC forward recursion, greedy vs. prefix beam search, shallow LM fusion | [Graves et al. (2006)](https://www.cs.toronto.edu/~graves/icml_2006.pdf); [Hannun (2017)](https://distill.pub/2017/ctc/) | [Lecture 7](lectures/lecture7.md) | [Assignment 7](assignments/assignment7.md) |
| 8 | Encoders & Conformer | Local vs. global time scales, subsampling, subwords (BPE/SentencePiece) and $T \ge U + R$, CNN vs. BiLSTM vs. Transformer, Conformer block, relative positional encoding, ablations | [Gulati et al. (2020)](https://arxiv.org/abs/2005.08100); [Rekesh et al. (2023)](https://arxiv.org/abs/2305.05084) | [Lecture 8](lectures/lecture8.md) | [Assignment 8](assignments/assignment8.md) |
| 9 | Transducer, SSL & Whisper | Causal/chunked streaming masks, RNN-Transducer (encoder + prediction + joint), self-supervised speech (wav2vec 2.0 / HuBERT), weak supervision at scale, Whisper filtering, multitask tokens, hallucinations & 30 s windowing | [Graves (2012)](https://arxiv.org/abs/1211.3711); [Baevski et al. (2020)](https://arxiv.org/abs/2006.11477); [Radford et al. (2023)](https://arxiv.org/abs/2212.04356) | [Lecture 9](lectures/lecture9.md) | [Assignment 9](assignments/assignment9.md) |
| 10 | Neural Audio Codecs | Discrete audio tokens for TTS & Speech LMs, bit rate vs. fidelity, EnCodec encoder-decoder, Vector Quantization, Straight-Through Estimator, Residual VQ (RVQ), multi-scale spectral & adversarial losses | [Défossez et al. (2022)](https://arxiv.org/abs/2210.13438); [van den Oord et al. (2017)](https://arxiv.org/abs/1711.00937) | [Lecture 10](lectures/lecture10.md) | [Assignment 10](assignments/assignment10.md) |
| 11 | Course Recap | End-to-end synthesis connecting Foundations → HMM/GMM → CTC → Encoders & Transducers → SSL, Whisper & Codecs | — | [Lecture 11](lectures/lecture11.md) | — |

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
- Tools & Libraries: [librosa](https://librosa.org/doc/latest/index.html), [torchaudio](https://docs.pytorch.org/audio/stable/index.html), [HuggingFace Transformers](https://github.com/huggingface/transformers), [jiwer](https://github.com/jitsi/jiwer), [PEFT](https://github.com/huggingface/peft), [Praat](https://www.fon.hum.uva.nl/praat/), [WASP](https://www.speechandhearing.net/laboratory/wasp/), [Montreal Forced Aligner](https://montreal-forced-aligner.readthedocs.io)
