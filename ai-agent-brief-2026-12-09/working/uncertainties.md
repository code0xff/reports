# Uncertainties

- The zero-address `payTo` report (s01) is self-reported by the finder, including the "2 live sellers" claim — plausible given the reproduction steps and the proposed one-line fix, but there is no independent confirmation that CDP Bazaar actually served those responses, only the issue author's account. _(unverified — single source)_
- Whether the x402 maintainers adopt the proposed default-reject policy as written, or something similar, is unresolved — this is a feature request, not a merged PR.
- The AVM Falcon-signature bug (s03) is demonstrated on TestNet against one public facilitator; whether other AVM facilitators share the same `hasSignature` gap is not established, only inferred from the fact that they share the same open-source verifier code.
- mppx's three patch releases are read from changelog entries, not from the underlying PRs or any incident report — it's not established whether any of the three gaps (credential reuse, replay bypass, fee-limit bypass) were exploited before the fix, or caught in review/testing.
