## Abstract

Three of this window's five items share a shape that the December 3 brief's items also had, but pushed one layer up: the gap isn't in what a protocol's reference code does, it's in what the protocol's *text* says to do. x402's Permit2 verification steps never told a facilitator to check a payment's destination against what the resource server actually listed — even though all three reference SDKs already make that check.[^s01][^s02] UCP's own webhook-retry rule contradicts the webhook standard it says it follows, in a way that would make a correctly-retrying business look like a replay attack to a correctly-verifying platform.[^s03] And a UCP contributor found that no one in a UCP checkout actually holds the string that AP2 requires hashing to bind a Payment Mandate to it — a gap that a related AP2 pull request works at from the other side, with a reference test for revoking a mandate after it has been optimistically verified but before it settles.[^s04][^s05][^s06] Separately, the TypeScript MPP implementation mppx shipped three patches that extend exactly this kind of binding work into new territory, plus a flat dollar cap on what a single payment link can authorize.[^s07][^s08][^s09] Google Cloud, for its part, shipped two agent-governance products on the same day: a token-misuse detector and an attested-enclave compliance architecture, both still short on the kind of technical detail that would let an outside implementer judge them.[^s10][^s11]

## Introduction

This is the standing brief on AI agents, developer tooling, and agent payments: frameworks, the rails connecting agents to merchants (x402, AP2, ACP, UCP, MPP, L402, Trusted Agent Protocol and successors), the card networks' and PSPs' agentic-commerce products, and agent identity and authorization. It covers December 1–4, 2026, checked against the fourteen briefs before it. Visa, Mastercard, and Stripe's own newsrooms again produced nothing datable to this window, continuing the silence the December 2 and 3 editions noted.

## What moved

### x402's Permit2 checks existed in three SDKs and in zero sentences of spec text

An issue filed against x402's core spec made a specific, checkable claim: the verification steps for the Permit2-based `exact` and `upto` EVM payment schemes never instruct a facilitator to compare the payment's intended recipient (`witness.to`) against the amount the resource server actually asked for (`payTo`), or to confirm the `spender` field names the scheme's own proxy contract rather than someone else's.[^s01] The author checked all three reference facilitators (TypeScript, Go, and Python), and all three already perform both checks, at specific, cited line numbers. A facilitator written to the spec's words rather than copied from the SDKs would not. The filer's proof-of-concept is simple: sign a Permit2 payment where `witness.to` points at the client's own address instead of the server's, and watch a spec-literal verifier accept it. A same-day pull request adds the missing steps and two error codes, `invalid_permit2_spender` and `invalid_permit2_recipient_mismatch`, without touching any SDK, because the SDKs needed no fixing — only the document describing them did.[^s02] It's still an open PR, not yet merged.

### UCP's retry rule and the webhook standard it says it follows disagree about what a timestamp means

A connector developer who implements UCP from both the business and the platform side flagged a specific contradiction: UCP's order-webhook spec requires a retried delivery to resend the *original* `Webhook-Timestamp`, set when the underlying event happened, while the Standard Webhooks convention UCP claims to follow defines that same header as the time of each delivery *attempt* — refreshed on every retry, and checked by receivers against a tolerance window to block replays.[^s03] Follow UCP's rule and a retry sent ten minutes after a down platform recovers carries a ten-minute-old timestamp; a platform that verifies with an off-the-shelf Standard Webhooks library, as most will, rejects it as a replay of an attack rather than accepting it as the compliant retry UCP told the business to send. The filer also points out that a related open proposal (PR #938) answers the same question the opposite way for a different kind of UCP event, which would make the spec internally inconsistent even once this particular case is fixed. A commenter building UCP merchant tooling pushed back on the premise within the thread: UCP's default signature scheme makes the RFC 9421 `created` field optional and carries no idempotency key on webhook deliveries, so `Webhook-Timestamp` is the only replay signal a receiver has at all. Their proposed fix keeps `Webhook-Timestamp` as the event time, exactly as #659 wrote it, and adds a mandatory `created` field for attempt-time freshness checks instead of redefining the field UCP already has.[^s03] No UCP maintainer has ruled between the two directions yet.

### UCP and AP2 are each discovering, from opposite sides, that the string binding them together doesn't exist

AP2 binds a Payment Mandate to a UCP Checkout by hashing a `checkout_jwt` string — a rule AP2's Verifiable Intent spec states precisely, down to the exact byte sequence to hash. The problem, a UCP pull request argues, is that no participant in a UCP checkout ever holds that string: a UCP checkout response is JSON, signed with a detached JWS, and nothing in the protocol produces a JWT for anyone to hash.[^s04] At least three different serializations are equally defensible readings of what UCP actually ships (the detached signature as transmitted, that same signature with its payload reinserted, or the checkout JSON canonicalized on its own), and the three hash to three different values.

```mermaid
flowchart LR
    A["One UCP checkout: JSON body + detached JWS signature"] --> B1["Reading 1: transmitted detached JWS"]
    A --> B2["Reading 2: JWS with payload reinserted"]
    A --> B3["Reading 3: canonicalized JSON body alone"]
    B1 --> C1["checkout_hash 1"]
    B2 --> C2["checkout_hash 2"]
    B3 --> C3["checkout_hash 3"]
    C1 -.-> D{AP2 binding check}
    C2 -.-> D
    C3 -.-> D
    D -.->|mismatch| E[Checkout and Payment Mandate fail to bind]
```
*Three equally spec-compliant ways to turn one UCP checkout into the string AP2 needs hashed, producing three different hashes and a binding check that only passes if both sides happened to guess the same way.[^s04]*

The PR proposes a fourth, explicit construction, derived from the business's existing `merchant_authorization` signature, so there's exactly one answer. Separately, and on AP2's own side of the same seam, a long-open AP2 issue asking for a standard mandate-verification and revocation flow got a concrete test case this window: a third-party reference implementation shows a voucher that passed optimistic off-chain verification correctly failing to settle once a revocation lands on-chain first, returning `ErrMandateRevoked` instead of a payout.[^s05][^s06] Neither change is AP2 or UCP's official position yet; both are proposals sitting in open pull requests.

### mppx keeps tightening the same bolt, and adds a dollar limit next to it

Three mppx patch releases this week extend the binding work the December 3 brief covered in x402 and UCP into the Tempo/MPP implementation itself. `0.22.5` adds a check for whether a reissued payment challenge still asks for what the payer actually approved, ignoring metadata that changes on every reissue so a cosmetic reissue doesn't look like a new request.[^s09] `0.22.6` adds the Tempo x402 facilitator's own recipient-binding check, `nonce-v1`, plus several Tempo-specific refusals the spec requires but earlier mppx versions didn't enforce.[^s07] `0.22.7` is less about binding and more about blast radius: a new `Link.maxPayment` setting caps what any single Stripe Link spend request can authorize at $500, before the user is even asked to approve it.[^s08]

### Google Cloud shipped two agent-governance products on the same day

On December 3, Google's Agent Anomaly Detection added a token-misuse detector (private preview, built for agents on ADK 2.1.0 or later) that runs a cheap statistical check on every session and escalates only flagged ones to a full LLM review, roughly two minutes behind the agent so it never blocks execution.[^s10] The same day, Google open-sourced a reference architecture it calls the "agentic compliance bridge": a hardware TEE that validates and anonymizes sensitive data behind remote attestation before it reaches an enclave-based tool, which is destroyed after each task, producing audit evidence the post maps to specific EU AI Act articles.[^s11] Both posts describe real architecture and link to real code or documentation, and both stop short of the API or configuration detail an outside implementer would need to judge either claim independently; the compliance mapping in particular is Google's own characterization.

## Why it matters

Read next to the December 3 brief, this window's items are the same binding problem recurring one layer up the stack. That brief found protocols whose *code* enforced a binding (a credential to a request) that their *spec text* hadn't gotten around to requiring explicitly. This window's x402 and UCP items are that exact pattern again — a correct implementation, an incomplete sentence. But the UCP/AP2 item is different in kind: there, neither side's code is wrong, because neither side's spec ever defined the artifact the binding depends on. That's not a documentation lag behind working code; it's two specs that each assumed the other had settled a question neither one actually had.

## Signals to watch

- Does x402 PR #4573 merge as written, or does a maintainer decide the spender check (lower-risk, since Permit2's own signature check would catch it at settlement) doesn't need the same urgency as the recipient check?
- A UCP maintainer ruling on #1182 and #938 together: the fix has to pick one meaning for `Webhook-Timestamp` across both, or the inconsistency just moves.
- Adoption of UCP PR #1166's `checkout_jwt` construction before any production implementation has to guess at one of the three readings itself.
- Google's token-misuse recall and precision numbers were measured on simulated legal-document traffic; watch whether they hold up on a different agent workload once the feature leaves private preview.

## Limitations

This brief rests on eleven sources: six from x402, UCP, and AP2 GitHub issues and pull requests, three from wevm/mppx release notes, and two from Google's own blogs. None has independent trade-press confirmation; every significance judgment here is this brief's own reading of primary-source text, consistent with the December 2 and 3 editions on this beat. Two of the three protocol items (the UCP/AP2 binding gap and the AP2 revocation reference) rest on pull requests that are open, not merged — what ships could differ from what's described. Google's ADK release v2.16.0 and other maintenance releases from the window were checked and found to carry no item-worthy claim beyond routine feature additions, so they are left out. Details are in `working/gaps.md` and `working/uncertainties.md`.
