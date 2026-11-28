# Claims

c01. Visa's experimental CLI now verifies an agent's owner with a personal US-issued Visa card and a one-time code, then issues the agent its own signing key registered in Visa's Agent Directory, separating who-the-agent-is from how-it-pays — a shift from the card itself standing in for both. (Announced Nov 22, 2026; reported by TokenPost Nov 27-28.) _(unverified — single source: only TokenPost has reported this)_

c02. Under the same update, an agent's purchases settle in OUSD on the Tempo network via the Machine Payments Protocol rather than against the verification card directly, and each paid request carries a Trusted Agent Protocol signature a merchant can check before charging. _(unverified — single source)_

c03. Visa's own head of Crypto Labs, in a Nov 24 interview, said on-chain agent payment volume across x402 and MPP combined is about $50,000/week and has been flat for six to eight months — undercutting the pace suggested by the identity/protocol build-out itself. _(vendor-stated; secondhand via a podcast interview, not a transcript this harness verified)_

c04. x402's batch-settlement facilitator, across its Go, TypeScript and SVM SDKs, now derives post-transaction channel balances from the confirmed receipt's events rather than from a fresh read of `channels`/`pendingWithdrawals` state after confirmation — closing a path where a lagging RPC node could return pre-transaction state and let the facilitator under- or over-credit a channel. Merged Nov 26-27, 2026.

c05. A separate x402 fix corrects `wrapFetchWithSIWx`, which previously picked a sign-in chain from the first payment option offered rather than from the connecting wallet's own signature type — causing sign-in to fail outright on auth-only routes and on multi-chain servers where the first option didn't match the signer. Merged Nov 27-28, 2026.

c06. Both the batch-settlement fix and the SIWx fix carry "AI disclosure: automated" or "drafted with AI assistance" notices from their authors — x402's own spec hardening is, in part, now written by the same category of agent the protocol exists to pay.

c07. Vroozi, a B2B procurement platform, filed a UCP proposal (Nov 28, 2026) asking the protocol to carry four fields on every purchase-changing operation — who it was for, who triggered it, an idempotency reference from the buyer's platform, and a matching reference from the supplier — so an auditor can later confirm a change happened once and determine who approved it, specifically for the case where an agent is relaying or modifying a human's purchase request.

c08. (Why it matters) The three items point the same direction without coordinating: payment rails are hardening around agent identity, trust boundaries, and auditability faster than agent-initiated transaction volume itself is growing, per Visa's own admission in c03.
