# Claims

c01. x402's Go, TypeScript, and Python SDKs each return different error identifiers for the same unregistered version/scheme/network case, and none of the three matches the four codes spec §9 defines — a contributor audit against `main` found Go also maps malformed payload bytes to a version error, a fourth divergence beyond the three languages' baseline disagreement.

c02. x402 issue #4774 proposes an optional `delivery-recovery` extension that lets a buyer recover a paid-for-but-undelivered resource without a second charge, keyed to a settled payment proof and a canonical request digest; three contributors (not the proposer) pushed the design toward signed outcome records and fencing-token leases rather than the original `txHash`-keyed draft, meaning the extension changed shape under review rather than shipping as proposed.

c03. x402's identity working group received two concrete submissions this window toward its Evidence Chain RFP — a vendor's already-running Base mainnet reference service (#66) and GoDaddy's ANS-based proposal to verify an offer's signer against the resource URL (#70) — both unreviewed by a maintainer and neither cross-referencing the other's approach, despite targeting the same RFP.

c04. A2A issue #2670 proposes a `skill_outcomes` field that lets an agent self-report which advertised skills a task actually delivered, deliberately excluding verification/signing from the core proposal — the author frames it as "the agent's report about its own work, nothing more," keeping evidentiary weight explicitly out of scope rather than building it in.

c05. Google's Gemini Enterprise now runs a managed A2A proxy (protocol version 0.3.0) in front of custom ADK, remote A2A, and Dialogflow agents, removing the need for developers to run their own A2A server — but the proxy's own documentation lists version-mismatch failures (A2A 1.0 clients sending `parts` instead of `content[].text]` get an HTTP 400) as a known rough edge for callers.

c06. (why-it-matters) A2A is accumulating production-grade infrastructure (Google's managed proxy) at the same time two of its immediate neighbors — UCP's message-signing coverage and A2A's own skill-outcomes design — are still working out what evidence, if any, travels with a call; the protocol is ahead of its own trust layer, not behind its transport layer, which is a different kind of immaturity than the plumbing-only gaps x402 keeps surfacing.
