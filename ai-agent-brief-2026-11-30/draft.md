## Abstract

Four agent-commerce protocol groups spent this window on the same unglamorous
problem from four different angles, with no sign any of them were talking to
each other. x402's Identity working group rewrote, twice, what counts as
evidence that a buyer agreed to a seller's terms before a purchase settles.[^s01][^s02]
UCP proposed the exact bytes that make its checkout signature readable as
the hash AP2 needs for its payment mandate — while AP2's own reference code
turned up a version of that same gap, shipping unsigned receipts on one of
its two code paths.[^s03][^s04][^s05][^s06] And the Agentic Commerce Protocol
picked up two new proposals, filed the same day, for binding what a buyer
approved to what a seller can prove it actually charged.[^s07][^s08] None of
this has shipped. All of it is the same question, asked four times.

## Introduction

This is the standing brief on AI agents, developer tooling, and agent
payments: frameworks, the rails connecting agents to merchants (x402, AP2,
ACP, UCP, MPP, L402, Trusted Agent Protocol and successors), the card
networks' and PSPs' agentic-commerce products, and agent identity and
authorization. It covers November 27-30, 2026, checked against the fourteen
briefs before it so nothing already told here runs twice. Card-network and
PSP newsrooms were checked and had nothing dated inside this window; this
edition's news is entirely at the protocol-repository level, across x402,
UCP, AP2, and ACP.

## What moved

### x402's Identity group decides a mislabeled purchase isn't the same as an unauthorized one

A principal authorizes a buyer agent to book domestic flights. The agent,
through a misread instruction or a routing quirk, books an international
one instead. Different liability rules apply, different documentation is
required, and the terms in play are ones the principal never agreed to.
x402's Identity working
group opened that exact scenario as a use case on November 22 and has been
arguing through the fix in public since: issue #56, the underlying
requirement that a seller's terms be evidenced and checked before
settlement, picked up its third dated revision on November 29, each one
folding in objections from named reviewers (septagos, maxchop) in the
comment thread.[^s01] The most recent change replaced a blunt
"unauthorized" outcome with a narrower one, "exceeded scope," specifically
for a purchase that used terms the buyer's principal never approved: a
distinction the group hadn't drawn two days earlier.[^s02] Nothing here has
reached RFP text yet; it's two linked GitHub issues, revised in step, by a
handful of named contributors who disclose having used an AI assistant to
help draft parts of the language.

### UCP tells AP2 which bytes its checkout signature covers — and AP2's own code shows why that gap bites

AP2 binds a payment mandate to a checkout by hashing one string, called the
`checkout_jwt`. UCP's checkout response never produces that string. It's
JSON, signed with a detached signature, and nothing in UCP's spec says
which bytes a "checkout_jwt" would be built from. An issue opened against
UCP on November 23 and turned into a pull request on November 29 points out
that this isn't actually a gap in the signature, just in naming it: UCP's
detached JWS and AP2's `checkout_jwt` hash are the same signature over the
same bytes, in two different serializations, and the fix is to say which
reading is canonical rather than leave three equally defensible answers
producing three different hashes.[^s03][^s04] Unremarked by either repo but
filed the same day: two pull requests against AP2's own reference
implementation show the identical failure mode already live in code. The
A2A merchant agent's payment processor was returning an unsigned receipt
where the spec requires a signed one, and the merchant agent never
published the public key that would let anyone verify a checkout signature
in the first place; both were already correct in the repository's parallel
MCP code path, and neither was caught until this week.[^s05][^s06] A cross-protocol
ambiguity and a same-repo inconsistency, surfacing in the same 72 hours, are
pointing at the same underlying weakness: a signature that nobody has
pinned down precisely enough for two implementations to agree on.

### ACP picks up two proposals for binding an approval to the charge it authorized

ACP's `complete` call charges a checkout session as it stands when the
request arrives, not as it stood when the buyer approved it — nothing in
the call identifies which state the buyer actually signed off on. Two
Standards Enhancement Proposals filed November 29 both close that gap,
differently. SEP #325 adds an optional `approved_purchase` digest the
seller must recompute and match before charging, returning 409 instead of
settling on a mismatch.[^s07] SEP #329 goes further, defining a standalone
receipt format, Verifiable Approval Receipts (VAR/1), that binds the exact
items, amounts, and approval window a buyer signed off on to the order that
executed, using an Ed25519 signature. Its authors designed it to sit beside
AP2's own mandate artifacts as a separate verification layer.[^s08] Both are
proposals "awaiting sponsor," ACP's lowest-confidence stage; most SEPs there
don't ship.

## Why it matters

Four protocol efforts spent this window on a version of the same question,
with no shared authorship and no cross-citation in any of the material this
harness could fetch: does the record of what a buyer approved actually
match what a seller can prove was charged or accepted. Each is closing it in
the piece of the stack it already owns — x402 in terms-of-service, UCP and
AP2 in the checkout signature, ACP in the charge itself. That convergence
isn't a coincidence worth a conspiracy theory; it is what happens when four
groups building the same kind of system, independently, hit the same
failure mode at roughly the same stage of maturity. It also says something
about where these protocols actually are. These are binding-and-evidence
gaps, the kind that surface once enough people are building real
integrations against a spec to find where it stays silent.

## Signals to watch

- Does x402 wg-identity #56 reach RFP text in this shape, or get revised
  again before the working group's next call?
- AP2 maintainers responding to UCP issue #905 / PR #1166 — agreement or
  disagreement with UCP's reading of which bytes `checkout_jwt` covers
  would both be news.
- Whether AP2 merges #408 and #409, and whether the same MCP-vs-A2A parity
  gap turns up elsewhere in the reference implementation.
- A sponsor for either ACP SEP, and a second protocol citing VAR/1 or
  UCP's checkout-JWT definition instead of reinventing it.

## Limitations

This brief rests on eight sources, all GitHub issues or pull requests from
the four protocol repositories themselves: two from x402's wg-identity, two
from UCP, two from AP2, and two from ACP. None has independent trade-press
confirmation, and none has merged. No card network or PSP newsroom
published anything datable to this window. The gaps this leaves are
recorded in `working/gaps.md`, including that the convergence this brief
describes is read from an absence of cross-citation, not a confirmed one.
