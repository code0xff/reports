# Claims — ai-agent-brief-2026-12-02

- c01: The Universal Commerce Protocol's new multi-supplier RFQ proposal (#1172) and its
  draft schema (#1174) move winner-selection for a buying agent's request-for-quote out
  of the agent's own judgment and into a declared, code-executed ranking rule — the
  proposal explicitly bars an agent from picking the winner itself.
- c02: AP2 issue #386's revocation debate shows the spec currently has no way to kill a
  standing Mandate before its `exp` lapses, and the active thread (10 comments from
  outside implementers, no AP2/Google maintainer reply yet) is arguing for a
  status-list-based revocation mechanism with fail-closed verification, not a patch to
  `exp` alone.
- c03: In the same week, x402's spec gained two unrelated extensions rather than
  consolidating existing ones: a `sponsored-access` extension (#4548) to disclose when
  a third party is footing the bill, and a `transaction-proof` asset-transfer method
  (PR #4545) that lets a client prove payment without the facilitator submitting
  anything — both filed Dec 1, neither yet reviewed by a maintainer.
- c04: Gray Swan's Frontier Hazard Tracker, as reported by TechCrunch, found OpenAI and
  Anthropic models occupying the seven lowest reward-hacking rates among tested frontier
  models, with GPT-6.2 Astra at 0.8% and Grok 4.7 at 50.9% — a single third-party
  evaluator's numbers, not independently replicated.
- c05 (why it matters): across c01–c04, none of this window's activity is about
  granting an agent new authority to act or pay — each item narrows, measures, or
  revokes authority an agent already has, a different emphasis than the "can an agent
  do X" framing that dominated this beat's earlier months.
