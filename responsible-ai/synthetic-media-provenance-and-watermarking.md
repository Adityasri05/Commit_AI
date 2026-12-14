# Synthetic Media Provenance and Watermarking

## Three different ideas

Synthetic-media transparency often combines mechanisms that solve different problems:

- **Provenance metadata:** records claims about origin, editing history, and software or device involved.
- **Watermarking:** embeds a signal in generated media that may be detectable later.
- **Detection:** estimates whether media may be synthetic or manipulated from observable patterns.

None is a universal proof of authenticity. Metadata can be stripped, watermarks can be degraded by transformations, and detectors can fail on unseen generators or ordinary media.

## Provenance workflows

A provenance record can be attached to an asset and updated as supported edits occur. A verifier checks the cryptographic binding between the record and the asset, then presents claims and signer identity to the user.

The record should distinguish:
- who or what made a claim;
- which asset or edit the claim describes;
- whether the signature and asset binding verify;
- what the system cannot establish.

A valid provenance credential establishes integrity of the signed claim, not that the claim itself is truthful.

## Watermarking trade-offs

Robust watermarks aim to survive resizing, compression, cropping, and format conversion. Stronger embedding may reduce visual or audio quality. Evaluation should measure detection accuracy under realistic transformations and false-positive rates on non-watermarked content.

Watermark absence must not be interpreted as proof that content is human-created. Open-source tools, post-processing, and platform transformations complicate universal detection.

## Responsible product design

- Provide clear labels for generated or materially edited content when appropriate.
- Preserve provenance through supported export and editing paths.
- Explain verification status and uncertainty in plain language.
- Avoid making high-impact moderation decisions from a detector score alone.
- Consider privacy: provenance metadata may expose device, creator, or workflow details.
- Provide correction and appeal mechanisms for false attribution.

## Evaluation plan

Build a test set covering multiple generators, real media, benign edits, compression, cropping, screenshots, and adversarial transformations. Report false-positive and false-negative rates by media type and transformation. Document the detector's supported scope and version.

## Practice

Take a test image, attach a provenance record using a supported tool, verify it, then re-encode or crop the image. Observe which claims remain verifiable and explain why the result is not a universal authenticity verdict.

## References

- [C2PA specifications](https://c2pa.org/specifications/specifications/)
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework)
