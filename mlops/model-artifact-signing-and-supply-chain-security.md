# Model Artifact Signing and Supply-Chain Security

## Why model files need provenance

A model artifact is executable-adjacent supply-chain input: it may contain serialized code, custom operators, tokenizer files, configuration, or dependencies. A model downloaded from an untrusted location can be replaced, tampered with, or packaged with unsafe components.

A checksum detects accidental or malicious changes only when the expected checksum itself is trusted. A digital signature links an artifact digest to an identity whose public key is trusted by the verifier.

## A practical release chain

1. Build the model in a controlled pipeline from versioned data and code.
2. Record source commit, training configuration, dependency lockfile, dataset references, and evaluation results.
3. Compute a cryptographic digest for each released artifact.
4. Create a signed provenance statement describing how it was built.
5. Store artifacts and attestations in access-controlled, immutable or versioned storage.
6. Verify signature, identity, digest, and policy before loading or deploying.

A signature proves that a trusted key signed particular bytes. It does not prove that training data was lawful, that the model is accurate, or that the build process was benign.

## What to attest

Useful metadata includes model version, source revision, build workflow identity, base model, training dataset identifiers, dependency versions, evaluation report, and artifact digests. Avoid embedding secrets or personal data in provenance.

Use a standard attestation format where possible rather than inventing a custom JSON schema. Sigstore/cosign and in-toto/SLSA provide established building blocks.

## Verification gate

A deployment pipeline should fail closed when:
- the artifact digest does not match;
- the signature is missing or invalid;
- the signing identity is not on the allowlist;
- the provenance predicate or builder identity violates policy;
- required evaluation evidence is absent.

Keep verification separate from deserialization. Prefer safe, documented model formats and avoid loading untrusted pickle-based artifacts.

## Common pitfalls

- Storing the checksum beside the artifact in the same mutable location.
- Treating a valid signature as proof of model quality.
- Reusing signing credentials in untrusted build jobs.
- Failing to rotate or revoke compromised keys.
- Omitting tokenizer, configuration, and custom-code dependencies from the release record.

## Practice

Create a toy release manifest containing a model file's SHA-256 digest and source commit. Sign the manifest in a test environment, modify one byte in the artifact, and verify that digest validation blocks deployment.

## References

- [SLSA framework](https://slsa.dev/)
- [Sigstore documentation](https://docs.sigstore.dev/)
- [in-toto framework](https://in-toto.io/)
