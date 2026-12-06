# Mel Spectrograms for Audio Machine Learning

Audio is a waveform: amplitude sampled over time. Many speech and audio models instead consume a time-frequency representation that exposes how energy is distributed across frequencies.

## From waveform to log-Mel features

1. Convert to a consistent sample rate and channel format.
2. Divide audio into overlapping frames (for example, 25 ms windows with a 10 ms hop).
3. Apply a window function to reduce spectral leakage.
4. Compute the short-time Fourier transform (STFT).
5. Take magnitude or power, then aggregate frequency bins using triangular Mel filters.
6. Apply log compression with a small numerical floor.

The Mel scale allocates more resolution to lower frequencies, approximately matching human pitch perception. A log-Mel spectrogram is commonly shaped as `[mel_bins, time_frames]`.

## Example with librosa

```python
import librosa
import numpy as np

wave, sr = librosa.load("audio.wav", sr=16000, mono=True)
mel = librosa.feature.melspectrogram(
    y=wave, sr=sr, n_fft=400, hop_length=160,
    win_length=400, n_mels=80, power=2.0
)
log_mel = librosa.power_to_db(mel, ref=np.max)
print(log_mel.shape)
```

These parameters are a starting point, not universal defaults. Match preprocessing to the model's training recipe.

## Important distinctions

- **STFT spectrogram:** frequency bins from Fourier analysis.
- **Mel spectrogram:** STFT energy projected onto Mel filters.
- **MFCC:** decorrelated cepstral coefficients derived from log-Mel energies, often retaining a smaller number of coefficients.

## Dataset and evaluation hygiene

- Keep sample rate, channel handling, normalization and clipping policy consistent.
- Split by speaker, recording session or source to avoid identity leakage.
- Use padding masks or length-aware batching for variable-duration clips.
- Evaluate with task-specific metrics: WER for transcription, event F1 for sound detection, and speaker-disjoint protocols for speaker tasks.

## Pitfalls

Resampling is not merely changing the sample-rate label; actually resample the waveform. Per-clip normalization can remove useful loudness information. Very short clips may not contain enough frames. Always listen to samples and visualize features before training.

## References

- [librosa feature documentation](https://librosa.org/doc/latest/feature.html)
- [torchaudio transforms](https://pytorch.org/audio/stable/transforms.html).