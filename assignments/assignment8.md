# Assignment 8

### Reading

[Gulati et al. (2020), _Conformer_](https://arxiv.org/abs/2005.08100), Section 2 and Table 3; [Rekesh et al. (2023), _Fast Conformer_](https://arxiv.org/abs/2305.05084), Sections 1–2.

### Implementation

Use PyTorch and HuggingFace `transformers` (`pip install transformers soundfile librosa`).

1. **Subsampling and the $T \ge U + R$ constraint.** Using `torch.nn.CTCLoss(blank=0, zero_infinity=False)`:
   - Create synthetic log-probabilities of length $T = 125$ (representing 10 s of audio after 8× subsampling from 10 ms frames) over a character vocabulary.
   - Evaluate the CTC loss on a target transcript of length $U = 120$ with $R = 8$ repeated adjacent characters (Lecture 8, Activity 1a), and again on $U = 40$, $R = 3$ (Activity 1b). Confirm which one produces `inf`.
   - Now reduce $U$ by a factor of 3 (simulating a subword tokenizer like BPE/SentencePiece) on the same $T = 125$ frames and confirm the loss is finite again.

2. **Inside a real pretrained CTC model.** Load `facebook/wav2vec2-base-960h` (or an Arabic CTC checkpoint on HuggingFace such as `jonatasgrosman/wav2vec2-large-xlsr-53-arabic`) and run it on a 3–5 s recording of your own voice (16 kHz).
   - Inspect the output logits tensor shape `(batch, T, vocab)`. What is the model's effective frame duration in ms, and what subsampling factor does that correspond to relative to 16 kHz samples?
   - Apply `softmax` along the vocabulary dimension and plot the probability of the blank token `<pad>` versus the top non-blank letter across all frames $t = 1, \dots, T$. What fraction of frames have blank as the argmax? Connect what you see to Lecture 7's *"peaky"* CTC slide.
   - Print the raw argmax token sequence **before** collapsing, then apply your `collapse` function from Assignment 7 and compare with `processor.batch_decode`.

3. **Encoder scaling with audio length.** Time forward passes of your pretrained encoder on audio clips of length 2 s, 5 s, 10 s, 20 s, and 30 s (on CPU or GPU; average 3 runs after 1 warm-up). Plot runtime vs. audio duration and explain how the shape reflects the encoder's self-attention cost ($O(T^2)$) vs. convolutional subsampling ($O(T)$).
