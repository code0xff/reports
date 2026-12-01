# Uncertainties — ai-agent-brief-2026-12-02

- UCP's multi-supplier RFQ (#1172, #1174) is a proposal and a draft, not merged into the
  spec. It depends on an unmerged PR (#930) and the draft PR's own author says "not
  requesting merge." Treat as a direction UCP is exploring, not a shipped feature.
- AP2 #386's revocation mechanism is one issue thread's worth of design discussion, not
  an accepted spec change. The SD-JWT VC Status List pattern it leans on is borrowed from
  an existing standard, but nothing shows AP2's maintainers have committed to it over
  other options (e.g., shorter `exp` alone, which the thread argues against).
- x402 #4548 (sponsored-access) and PR #4545 (transaction-proof) are both single-author
  proposals filed the same day, each with at most one outside comment and no maintainer
  signal. Framing them together as "x402 grows in two directions" is this brief's own
  synthesis of a pattern, not a claim either author or x402's maintainers have made.
- Gray Swan's Frontier Hazard Tracker numbers (c04) come from one third-party evaluator,
  relayed through a single TechCrunch article. Gray Swan's own methodology, sample sizes
  per model, and conflicts of interest (if any, beyond the self-reported "independently
  funds its public evaluations") were not independently verified in this pass.
- The "why it matters" synthesis — that this window's activity is about constraining or
  measuring authority already granted, rather than granting new authority — is this
  brief's own reading across four otherwise-unconnected items; none of the four sources
  makes that comparison itself.
