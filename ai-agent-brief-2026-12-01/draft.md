## Abstract

Google shipped the most concrete thing in this window: agent governance for
GKE, in preview as of today, that identifies each agent with a SPIFFE
certificate and authorizes it down to the individual MCP method — allow
`get_order_status`, block `cancel_order`.[^s05] AWS announced agents living
inside Office-style documents, with one agent handing a task to another
inside its own product suite.[^s02][^s03][^s04] And in the x402 payment
protocol's identity working group, a new issue asks a question neither of
the other two has to answer yet: once an agent acts, what proves which
specific request produced the result.[^s01] None of the three talks to the
others. All three spent the window on the same unresolved question: not
whether an agent can act, but whether anyone can later tell which agent did,
acting on whose authority, for which request.

## Introduction

This is the standing brief on AI agents, developer tooling, and agent
payments: frameworks, the rails connecting agents to merchants (x402, AP2,
ACP, UCP, MPP, L402, Trusted Agent Protocol and successors), the card
networks' and PSPs' agentic-commerce products, and agent identity and
authorization. It covers November 29 – December 1, 2026, checked against the
fourteen briefs before it. The payment-protocol thread that filled the last
three editions — x402, UCP, AP2, and ACP all closing versions of the same
buyer-approval-to-charge gap — mostly went quiet: those four repositories'
cited issues picked up more comments but no revisions substantive enough to
report again. One exception opened in x402's identity group, covered below.

## What moved

### A GKE agent gets a certificate before it gets a tool call

Google's existing agent-governance product, already available for Cloud Run
and for agents running across clouds or on-prem, now covers GKE as of today,
through a new "Agent Gateway."[^s05] Each agent carries a Kubernetes
deployment label (`registry.gke.io/functional-type: "AGENT"`) and gets a
short-lived SPIFFE certificate injected automatically; every call it makes
runs over mTLS keyed to that identity. The policy layer reads the call itself,
not just who is calling: a `GCPAuthzPolicy` resource can allow the MCP method
`tools/call` for a tool named `get_order_status` while blocking the same
method for `cancel_order`, and an egress policy can condition access on a
tool's own metadata, such as whether it is tagged read-only. None of this
reaches general availability today — ingress and egress are in preview,
east-west traffic inside the cluster is in a narrower "gated preview," and
Agent Sandbox support is "coming soon" — but it is a shipped mechanism with a
preview date attached, described by the vendor's own post rather than a
third party. _(vendor-stated)_

### AWS puts agents inside the document, and lets one hand a task to another

AWS announced Quick Docs, Sheets, and Slides: Office-style apps built, in
AWS's words, "for people and agents to work together in the cloud from first
draft to final version."[^s02] An agent can make a tracked edit or leave a
comment; each change appears as a suggestion tied to its source rather than a
silent overwrite, and a visible cursor shows where it is working.[^s03] Quick
Docs reaches preview in December, Sheets and Slides in January.[^s04] The one
detail that touches this brief's through-line: AWS's own example has Quick
preparing a task brief and, with the user's approval, handing it to Kiro, its
coding agent, which updates code while the user watches.[^s02] That hand-off
is real, but internal: two AWS-owned agents inside one product family.
Nothing on AWS's page says whether a third party's agent could ever be the
one on the receiving end.

### x402's identity group opens a third version of the receipt-binding question

Three times in two weeks, x402's wg-identity has had to decide what a signed
receipt actually proves. First it was whether a buyer agreed to a seller's
terms before paying. Then it was distinguishing a mislabeled purchase from an
unauthorized one. The newest issue, filed November 30 and still sitting
untouched in "Needs Triage," asks a narrower question than either: a receipt
can show the terms and that something was delivered, but nothing in the
current Signed Offers & Receipts extension ties it to one specific request,
so a retried call under identical terms produces a receipt indistinguishable
from the original.[^s01] The proposal — freeze an attempt identity at the
moment a component first sees the request, derived only from what arrived,
resolved the same way whether the call settles or is refused — explicitly
does not touch the existing extension; it would sit beside it. No comments, no
reviewers weighing in yet, unlike #56 and #57 before it. The gap it targets
is not hypothetical: an earlier academic read of x402, covered in this
site's [Five Attacks on x402](../five-attacks-on-x402/), reported 248 grants
from a single payment when a server released a resource without first
recording payment identity atomically.

## Why it matters

The common thread across a payment-protocol proposal, a product launch, and
an infrastructure feature is where each one chose to spend its effort this
window: pinning the doing to a who, a what, and a when after the fact, once
the agent has already acted. Google answers that at the infrastructure
layer, by certificate and method name. x402's
working group is trying to answer it at the protocol layer, for a single
request. AWS hasn't answered it yet — its cross-agent hand-off is a feature
demo, not a spec, and nothing on its page says whether a third party's agent
could ever be the one Quick hands work to. Put next to each other, the gap
between "shipped, scoped, and preview-dated" (Google) and "announced, named,
and internal-only" (AWS) is itself a reading of how far each company's
governance thinking has gotten relative to its product.

## Signals to watch

- Whether x402 wg-identity #56 and #57 — revised twice already — pick up a
  third revision that folds in #58's attempt-identity framing, the way #57
  absorbed #56's terminology two weeks ago.
- The first comment on #58, and who makes it.
- Whether AWS publishes anything describing the Quick-to-Kiro hand-off as a
  general mechanism rather than a one-off integration — an API, a spec, a
  name for the protocol between the two agents.
- GKE Agent Gateway reaching general availability, and whether its SPIFFE/
  mTLS identity model gets reused for the cross-cloud and on-prem governance
  Google says already exists, or stays GKE-specific.

## Limitations

This brief rests on five sources: one GitHub issue from x402's wg-identity,
one AWS primary announcement, two news articles corroborating it, and one
Google Cloud blog post. No card network or PSP newsroom published anything
datable to this window; a broader search turned up only older material on
Mastercard Agent Pay and Stripe's Agentic Commerce Suite. The "why it
matters" reading — that identity and attribution, not capability, is where
three unrelated organizations spent this window — is this brief's own
synthesis; none of the three sources cites or responds to the others. Details
are in `working/gaps.md` and `working/uncertainties.md`.
