# Assignment 9

### Reading

[Radford et al. (2023), _Robust Speech Recognition via Large-Scale Weak Supervision (Whisper)_](https://arxiv.org/abs/2212.04356), Sections 2 and 3.3; [Baevski et al. (2020), _wav2vec 2.0_](https://arxiv.org/abs/2006.11477), Section 1–2; [Graves (2012), _Sequence Transduction with RNNs_](https://arxiv.org/abs/1211.3711), Section 2.

### Implementation

Use HuggingFace `transformers` (`openai/whisper-tiny` and `openai/whisper-small`) and `jiwer` (`pip install transformers jiwer soundfile librosa`).

1. **Text normalization and WER vs. CER.** Collect 5 short Arabic clips (your clips from Assignment 1 plus 3–4 more covering at least two conditions, e.g., quiet vs. noisy or MSA vs. colloquial dialect) and transcribe them with `openai/whisper-small` (`language="arabic"`, `task="transcribe"`).
   - Compute both **WER** and **CER** with `jiwer` on the **raw** transcripts first.
   - Write an `arabic_normalize(text)` function that strips diacritics (tashkeel) and tatweel, unifies alef forms (`أ إ آ → ا`), normalizes `ة → ه` and `ى → ي`, and removes punctuation.
   - Recompute WER and CER after normalization. How many percentage points did the normalizer alone change WER? Report both overall and per-condition numbers (quiet vs. noisy / MSA vs. dialect).

2. **Multitask tokens and speed-accuracy trade-off.** On the same clips, run `openai/whisper-tiny` and `openai/whisper-small`:
   - Compare WER, CER, and Real-Time Factor ($\text{RTF} = \text{inference time} / \text{audio duration}$) between `tiny` and `small`.
   - Leave the language token unset on one clip to test **automatic language identification**, and switch to `task="translate"` on one Arabic clip to inspect English translation output.

3. **Probing the 30-second window.**
   - Generate a 30-second clip of low-amplitude room noise / near-silence (or record 30 s of a quiet room with occasional 5 s pauses around one short spoken sentence). Run `openai/whisper-small` on it and record any **hallucinated** text.
   - Concatenate or record a clip longer than 45 seconds. Transcribe it first by slicing naively into hard 30 s chunks, and compare with Whisper's built-in chunked / long-form decoding (`return_timestamps=True`). Point to at least one boundary error (dropped word, repeated phrase, or timestamp drift) caused by the fixed window.
