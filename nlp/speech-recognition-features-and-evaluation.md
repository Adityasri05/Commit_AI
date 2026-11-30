# Speech Recognition: Features and Evaluation

Automatic speech recognition (ASR) maps audio to text. Common architectures include CTC, attention encoder-decoder models, and transducers. Data preparation and evaluation policy strongly affect real-world performance.

## Audio representation

A waveform is a sequence of samples. Its sample rate (for example, 16 kHz) determines samples per second. Relabelling a sample rate does not resample audio.

A common feature pipeline computes a short-time Fourier transform, applies Mel filter banks, and takes log energies to produce a log-Mel spectrogram. Window length and hop size control time-frequency resolution.

## Dataset preparation

Track sample rate, channels, duration, speaker, language, and recording conditions. Split by speaker or session to avoid voice-identity leakage. Normalize transcripts consistently and handle silence, clipping, noise, and truncated utterances. Augment with plausible noise, reverberation, or speed changes.

## Decoding

CTC emits frame-level token probabilities and a blank symbol. Greedy decoding collapses repeated tokens and blanks; beam search considers multiple paths. A language model may improve fluency but can introduce domain bias. Autoregressive encoder-decoder models generate tokens sequentially and have different latency characteristics.

## Metrics

Word Error Rate:

WER = (substitutions + deletions + insertions) / reference word count

Character Error Rate is useful where word boundaries are less informative. WER can exceed 100% when insertions are numerous.

Always document case, punctuation, number normalization, Unicode, tokenization, language, test-set composition, and whether an external language model was used.

## Error analysis

Break down errors by accent, speaker, noise, device, speaking rate, named entities, code-switching, and domain vocabulary. Report real-time factor and latency alongside quality.

Pitfalls: splitting one speaker across train/test, incorrect resampling, comparing incompatible normalization policies, tuning on test transcripts, and hiding subgroup failures behind one average.

Further reading: https://huggingface.co/docs/transformers/tasks/asr and Graves et al. (2006), Connectionist Temporal Classification.
