# Claims — ai-agent-brief-2026-12-01

- c01: x402 wg-identity issue #58 (opened Nov 30, 2026) proposes a per-attempt
  identity requirement — frozen at ingress, derived from the request as
  received, resolved identically by settle and refusal paths — that is
  additive to, and explicitly does not modify, the existing Signed Offers &
  Receipts extension.
- c02: As of this brief, issue #58 has zero human comments and sits in
  "New / Needs Triage" on the WG Identity board — a freshly filed problem
  statement, not a working-group consensus position or a spec change.
- c03: AWS announced (Nov 30, 2026) that Quick Docs enters preview in
  December 2026 and Quick Sheets/Slides in January 2027, with agents able to
  make tracked edits and comments inside documents, each visible via its own
  cursor, and changes surfaced as suggestions rather than silent writes.
- c04: AWS's own example of agent-to-agent delegation — Quick preparing a
  task brief and, with user approval, handing it to AWS's Kiro coding agent —
  is a named, single-vendor workflow, not an interoperable cross-vendor
  hand-off protocol.
- c05: Google announced (Dec 1, 2026) that agent governance for GKE —
  SPIFFE-based agent identity, mTLS transport, and MCP-method-aware
  authorization policy via a new "Agent Gateway" — is available in preview,
  extending governance Google already offers for Cloud Run and cross-cloud/
  on-prem agents.
- c06: Google's GKE policy model authorizes at the level of the individual
  MCP method and tool name (e.g., permitting `get_order_status` while
  blocking `cancel_order`), not at a coarser session- or user-level grant.
- c07 (why it matters): three unrelated lanes this window — a payment-protocol
  working group, a product launch, and cloud infrastructure — converged on
  the same open problem: not whether an agent can act, but whether the
  specific request, agent, or action behind a given change can be
  attributed and governed after the fact.
- c08 (why it matters): none of today's three items closes that gap across
  vendors. x402's proposal is unmerged and uncommented; AWS's hand-off is
  single-vendor; Google's SPIFFE identity is scoped to GKE's own gateway, with
  its cross-cloud equivalent undocumented on the page fetched for this brief.
