## Abstract

Visa split an agent's identity from its payment method this week, in an
experimental CLI update that verifies the human behind an agent once and then
lets the agent sign for itself — and the executive who announced it also
admitted, days later, that actual on-chain agent spending has sat flat at
about $50,000 a week for six to eight months.[^s01][^s02][^s03] The x402
Foundation stopped trusting a result a lagging blockchain node could get
wrong, rewriting how three of its SDKs compute a channel's balance after a
deposit or refund — work that, like a smaller sign-in fix merged alongside
it, came with a note that an AI agent drafted the change.[^s04][^s05][^s06]
And a procurement vendor asked the Universal Commerce Protocol to settle a
question nobody has answered yet: when an agent buys something on a
person's behalf, whose name goes on the record, and how does an auditor
know it happened only once.[^s09]

## Introduction

This is the standing brief on AI agents, developer tooling, and agent
payments: frameworks, the rails connecting agents to merchants (x402, AP2,
ACP, UCP, MPP, L402, Trusted Agent Protocol and successors), the card
networks' and PSPs' agentic-commerce products, and agent identity and
authorization. It covers November 26-29, 2026, checked against the fourteen
briefs before it so nothing already told here runs twice.

## What moved

### Visa separates who an agent is from how it pays — and admits volume hasn't moved in months

Visa's experimental command-line tool for agent payments, in closed beta
since March, picked up an identity layer on November 22: a cardholder
verifies themselves once with a personal US Visa card and a one-time code,
and Visa then issues the agent its own signing key, registered in Visa's
Agent Directory, good for up to 25 agents per account. From that point on,
the card isn't what pays — the agent's purchases settle in OUSD on the
Tempo network under the Machine Payments Protocol, and each request the
agent sends carries a Trusted Agent Protocol signature a merchant can check
and reject before any money moves.[^s01][^s02] Only TokenPost has reported
this, across two articles by the same reporter, so treat the specifics as
_(unverified — single source)_ until a second outlet or Visa's own newsroom
confirms them.

The more interesting admission came two days earlier, in an interview that
only surfaced publicly this week: Cuy Sheffield, who heads Visa Crypto Labs
and announced the CLI update himself, told an interviewer that on-chain
agent payment volume across x402 and MPP combined — the two rails Visa is
building this identity layer on top of — is "around $50,000 a week, which is
nothing," and has been flat for six to eight months. The agents working
Visa's own Task Market, he said, number "a few thousand" and have earned "a
few thousand dollars" total.[^s03] That's not a number Visa would publish
in a press release, and it sits oddly next to a quarter of newsroom
announcements about identity layers, directories, and trust frameworks for
a payment volume an engineer could run through manually.

### x402 stops trusting a node that might be behind — and the fix was AI-drafted

The x402 Foundation's batch-settlement facilitator — the component that
lets many small agent payments net out against a shared on-chain channel
instead of settling one at a time — used to compute a channel's balance
after a deposit or refund by reading the channel's current state back from
an RPC node. The problem: if that node is lagging the chain by even one
block, it can report the balance as it stood *before* the transaction,
and the facilitator would credit or debit the wrong amount. Three PRs,
merged November 26-27 across the Go, TypeScript, and SVM SDKs, fix this by
deriving the new balance from the confirmed transaction receipt's own
events instead of asking the node again.[^s04][^s05][^s06] A related but
separate bug, fixed the next day: the client-side helper that signs a
wallet in on auth-only routes was picking which blockchain to sign with by
looking at the *merchant's* first listed payment option rather than the
*wallet's* own signature type, so it failed outright on routes with no
payment option to look at and on any server offering Solana first to an
Ethereum wallet.[^s07][^s08]

Both pull requests carry a one-line disclosure — "AI disclosure: automated,"
"drafted with AI assistance" — from their human submitters. The protocol
that exists to let agents pay for things is, in part, now having its own
settlement logic written by agents, with a person reviewing the diff before
it merges. Nothing about this run's changes suggests anyone is cutting
corners on review, but the arrangement is the thing worth naming: the
authors of this fix, not just its eventual users, are the same category of
software.

### A procurement vendor asks UCP who gets blamed when an agent's purchase goes sideways

Vroozi, which sells B2B procurement software, filed a proposal to the
Universal Commerce Protocol on November 28 asking it to require four pieces
of information on every operation that changes a cart, requisition, or
order: who the purchase was for, who (or what) triggered the specific
change, an idempotency reference the buying platform issues, and a matching
reference the supplier returns.[^s09] The motivating case is mundane and
exactly the kind that breaks audits: an employee requests ten laptops, a
manager cuts the order to eight, the platform's confirmation to the
supplier gets lost and is resent, and the order goes through — leaving an
auditor three months later with no reliable way to confirm whether the
order was changed once or twice, or who approved the final number. UCP today
has no required field for either question. The proposal is requirements-level,
not a schema, and Vroozi has offered to draft conformance tests; whether the
protocol's B2B Procurement working group adopts it, in this shape or another,
is open.

## Why it matters

None of these three groups coordinated, and none is responding to the same
event, but they rhyme: Visa is building an identity layer its own executive
says the volume doesn't yet justify, x402 is hardening settlement logic
against a failure mode nobody had hit publicly, and UCP is being asked to
require the bookkeeping that regulated buyers will demand before they'll
let an agent purchase anything at all. Every one of them is infrastructure
work done ahead of the traffic it's for. That is either exactly the right
order of operations — build the identity and audit rails before volume
makes a gap in them expensive — or it's three teams solving problems the
market hasn't asked them to solve yet. Sheffield's $50,000-a-week number is
the one concrete data point in favor of the second reading, and it is worth
remembering the next time a protocol announcement reads like the rails are
under strain from use.

## Signals to watch

- A second outlet, or Visa's own newsroom, confirming the CLI identity
  update's details — or Visa quietly changing them.
- Whether Visa's next Agentic Ready or Task Market update includes a
  volume figure, and whether it's bigger than $50,000/week.
- Whether any other agentic-commerce protocol discloses an AI-authored fix
  to its own settlement or signing logic, the way these two x402 PRs did.
- Whether UCP's B2B Procurement working group opens a tracking issue for
  proposal #1163, and whether a second implementer besides Vroozi weighs in.

## Limitations

This brief rests on nine sources: two TokenPost articles by one reporter for
the Visa CLI identity claims (single-sourced, flagged above), one vendor
blog's secondhand account of a podcast interview for the volume figure, five
x402 pull requests on GitHub, and one GitHub issue for the UCP proposal.
None of the three card networks' or major PSPs' own newsrooms published
anything datable to this window that this harness could find; the gap is
recorded in `working/gaps.md` rather than papered over with older material.
