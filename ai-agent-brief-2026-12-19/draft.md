## Abstract

x402's own SDKs can't agree on what to call an error they all hit the same way: Go, TypeScript, and Python each return something different for an unsupported version, scheme, or network, and none of the three matches what the spec actually defines. That kind of plumbing gap keeps surfacing on this protocol even as its identity working group collects the opposite kind of work: two unrelated proposals this window for how a third party could later verify what happened during a payment. Meanwhile A2A, the protocol two neighboring specs are starting to build on top of, picked up a managed, production-grade proxy inside Google's Gemini Enterprise (real infrastructure, not a reference implementation) in the same week that both A2A itself and UCP, which wants to run signed messages over an A2A binding, are still deciding what evidence should travel alongside a call.

## Introduction

This brief covers 2026-12-16 through 2026-12-19, continuing a standing watch on agent frameworks and tooling, agent-to-agent and agent-to-merchant payment protocols (x402, AP2, ACP, UCP, MPP, L402, Visa's Trusted Agent Protocol, and related work), and agent identity, discovery, and authorization. A web search for card-network and PSP activity in this window (Visa, Mastercard, Stripe, PayPal) turned up nothing dated inside it; see Limitations. Background on x402's architecture is in [x402 protocol](../x402-protocol/); on agent-to-agent trust generally, see [Know Your Agent](../know-your-agent-kya/).

## What moved

Three SDKs maintained by the same foundation can't agree on how to report the same failure. Issue #4783 lays out what each of x402's reference implementations returns when a resource server advertises a version, scheme, or network that has no registered facilitator: spec §9 defines four codes for this (`invalid_x402_version`, `invalid_scheme`, `unsupported_scheme`, `invalid_network`), but only Go returns a code at all, and neither of its two matches §9.[^s01] TypeScript throws; Python raises. A contributor who audited the claim against `main` found a fourth wrinkle the filer hadn't caught: Go also maps malformed payload bytes, not just an unregistered network, to the same version-error code, conflating two failures a caller would want to distinguish.[^s01] Nobody from the three SDK teams has reconciled this yet.

A newer proposal is getting the opposite treatment: active, substantive pushback before it even ships. Issue #4774 proposes an optional `delivery-recovery` extension so a buyer whose payment settled but whose delivery failed (a dropped connection, a server crash mid-response) can recover the paid-for resource without a second charge, keyed to the original settlement proof and a canonical request digest.[^s02] Three contributors who are not the proposer pushed back the same day. The sharpest objection: the draft's plan to key recovery on the transaction hash doesn't work, because "`txHash` is neither unique per payment nor held by the client in failure mode 1," meaning a client that never saw its own transaction confirm has no hash to present.[^s02] The thread is now debating signed outcome records and fencing-token leases instead. Whatever lands, it won't be the design the issue opened with.

x402's identity working group, meanwhile, got two unrelated answers to the same open question: how does a third party later confirm what happened during a payment? Neither submitter appears to know about the other. Issue #66 is a vendor's pitch for an already-running Base mainnet service: pre-payment checks that return a signed receipt, matched afterward against the settled on-chain transfer.[^s03] That claim is the vendor's own, made while soliciting a slot in the working group's Evidence Chain RFP, so treat it as asserted rather than confirmed. Issue #70, filed two days later by a GoDaddy engineer on the Agent Name Service team, takes a different angle: using ANS records attached to a 402 response to confirm the seller is who it claims, then checking that the key which signed the offer is actually authorized to sign for that specific resource URL.[^s04] The proposal offers two ways to establish that authorization, a hash-pinned document at the seller's own domain or an explicit certificate grant, but by the filer's own account only an offline proof of concept exists; live verification against the real ANS infrastructure is untested.

A2A took a more deliberate stance on the same underlying problem: how much should a protocol vouch for an agent's own claims about what it did? Issue #2670 proposes a `skill_outcomes` field on `TaskStatus`, letting an agent report which of its advertised skills a task actually used and whether each succeeded, partially completed, or failed.[^s05] The design choice worth noting is what the proposer left out: no signing, no independent verification, by design. "`skillOutcomes` is the agent's report about its own work, nothing more," the author wrote in response to a question about scope.[^s05] It's an explicit claim/evidence split — useful for routing and billing, and not meant to answer the trust question wg-identity is working on in parallel.

The same week, A2A picked up real production weight. Google's Gemini Enterprise now runs a managed A2A proxy, speaking protocol version 0.3.0 over HTTP+JSON, in front of custom ADK agents, remote A2A agents, and Dialogflow agents, so a developer no longer has to stand up their own A2A server to make an agent reachable that way.[^s06] The rough edge in Google's own documentation is a version mismatch: a client built against the newer A2A 1.0 SDK sends `parts` where the 0.3.0 schema expects `content[].text`, and gets back an unhelpful `HTTP 400 Unknown name "parts"` with no indication of what actually went wrong.[^s06]

```mermaid
sequenceDiagram
    participant C as Client (A2A 1.0 SDK)
    participant P as Gemini Enterprise A2A proxy (v0.3.0)
    participant A as Custom/Remote agent
    C->>P: message:send { parts: [...] }
    P->>P: validate against 0.3.0 schema
    P-->>C: HTTP 400 Unknown name "parts"
    Note over C,P: client never learns the real cause is a version mismatch
```
The diagram's point is the last two arrows: the proxy's error names the wrong field, not the version gap that caused it, so the caller is left guessing.

That version mismatch is a small thing on its own, but it's the same shape as a bigger gap one layer up. Issue #1281, filed against UCP the day before, flags that UCP's message-signing page claims RFC 9421 signing "allows the same RFC 9421 signature mechanism to apply uniformly across all UCP transports," but the spec text only covers REST and MCP. A2A isn't mentioned at all, and UCP's own A2A checkout binding doesn't say whether a message needs signing either.[^s07] A protocol whose checkout flow can run over A2A doesn't yet say whether that flow is signed.

## Why it matters

A2A is no longer just a specification other projects cite; it is now carrying production traffic through a major vendor's managed proxy. That's a different kind of maturity than most of what this beat usually tracks: not a new wallet integration or a spec PR, but a cloud provider removing the need to run your own server at all. The uncomfortable timing is that this happened in the same week A2A's own working group is still deciding how much weight a self-reported outcome field should carry (#2670), and UCP discovered its signature guarantees don't reach the A2A binding it already has (#1281). x402 shows a related but distinct pattern. Its plumbing keeps drifting out of sync with its own spec (three SDKs, three error codes) even as its identity group accumulates real proposals for the layer above that plumbing: proof of what happened, not just how to make it happen. Put together, the protocols on this beat aren't maturing evenly. The parts that move money or route calls are shipping ahead of the parts that would let anyone outside the transaction later confirm it went the way everyone agreed it would.

## Signals to watch

- One of the three x402 SDK teams committing to a single error-code mapping, versus #4783 sitting as an open audit with no owner.
- The shape #4774 settles into: signed outcome records and fencing-token leases, as the pushback suggests, or something closer to the original `txHash`-keyed draft.
- wg-identity triaging #66 and #70 together, versus the Evidence Chain RFP collecting parallel submissions that never get compared.
- A maintainer response on #2670 settling whether skill outcomes stay in A2A core or move to an extension, and whether a future revision adds the verification this version explicitly excludes.
- UCP's Technical Committee closing #1281 now, given that its own checkout flow can already run over the binding in question, instead of letting it sit.

## Limitations

A web search for Visa, Mastercard, Stripe, and PayPal agent-commerce news in this window found nothing dated inside it. The card-network side of this beat was quiet, not unreachable. AP2 and ACP produced no activity worth reporting this window either. Three of the five items here (#4774, #66, #70) are open proposals with no maintainer disposition yet, and the "why it matters" reading connects three separately-filed issues that no source discusses together: it is this brief's synthesis, not a claim any one source makes.
