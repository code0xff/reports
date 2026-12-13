# Uncertainties

- The x402 SDK fixes (c01) are vendor/project-stated: the PR descriptions assert the bugs are closed, but nothing external has tested the fixed code paths under the concurrent-retry conditions that produced the original double-charge bug.
- The "clearing" scheme (c02) is brand new and unreleased in any SDK beyond the companion TypeScript client — adoption, and whether other language SDKs (Python, Go) ever implement it, is unknown.
- mppx's new default sponsorship cap (c03) is a behavior change shipped in a patch release (0.22.11), not a major version — it will silently change behavior for any deployment that upgrades without reading the changelog, and real-world impact (how many integrators hit the cap) is unmeasured.
- Google's "three in four" figure (c04) comes from Google's own internal evaluation methodology (1,300+ runs, a secret answer key) with no published dataset or reproduction by an outside party; the exact task distribution and what counts as a "hidden answer key" are not independently verifiable. _(vendor-stated)_
- AP2 issue #393 (c05) is one community member's reading of the spec diff between v0.1 and v0.2; it is a credible, well-documented technical observation, but it is not yet a project-acknowledged gap, and the project may have an answer not yet posted publicly. _(early signal)_
