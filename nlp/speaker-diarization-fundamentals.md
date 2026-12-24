# Speaker Diarization Fundamentals

Speaker diarization answers “who spoke when?” in an audio recording. ASR produces words; diarization assigns speaker identities to time regions. Meeting transcription often combines both.

## Typical pipeline

1. Voice activity detection finds speech regions.
2. Segmentation creates speech chunks, sometimes with overlap.
3. Speaker embeddings map segments to vectors representing vocal characteristics.
4. Clustering groups segments likely belonging to the same speaker.
5. Re-segmentation refines boundaries and handles overlap.
6. Optional ASR alignment attaches words to diarized time intervals.

## Evaluation

Diarization error rate (DER) combines missed speech, false alarm speech, and speaker confusion under a specified collar and overlap policy. Jaccard error rate is another measure. Always state scoring settings; values are not comparable when overlap handling differs.

## Practical exercise and pitfalls

Use a permitted public multi-speaker recording. Run VAD, extract embeddings, cluster them, and visualize a timeline. Inspect short turns, noise, and overlapping speech.

Embeddings are affected by channel and emotion. Short utterances provide weak clustering evidence. Overlap cannot always be represented by one speaker label. Voice recordings are identifiable data, so consent and retention controls matter.

References:
- pyannote.audio: https://docs.pyannote.ai/
- NIST Rich Transcription evaluation: https://www.nist.gov/itl/iad/mig/rich-transcription-evaluation

Key takeaway: diarization is temporal segmentation plus clustering; report scoring assumptions and test overlap and short turns.
