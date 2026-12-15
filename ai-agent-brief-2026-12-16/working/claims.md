# Claims

c01. x402 issue #4740 proposes a DNS TXT record (`_x402-payto.<host>`) signed by the receiving wallet, so a client can verify `payTo` independently of the server that issues the 402 — addressing the case where that server itself is compromised.

c02. A commenter on #4740 (a live x402 seller) reports that four weeks after rotating their receiving address on 2026-11-16, two third-party directories were still serving the retired address to agents as of 2026-12-13 — one holding 26 stale rows, one also carrying a stale price — even though the live 402 endpoint was correct throughout; this shows the open problem is copy staleness, not just origin forgery, and a signed record without a date cannot distinguish a stale-but-true commitment from a forged one.

c03. x402 issue #4710 proposes an optional `negotiation` extension letting a client submit a signed offer and receive ACCEPT/COUNTER_OFFER/REJECT, enabling volume pricing and buyer-initiated pricing that the fixed-price v2 challenge model cannot express today.

c04. Review on #4710 moved the reference implementation from an unenforceable "extension-only" negotiated price to a normative "requote" profile where the agreed price is reduced into `accepts[].amount` at the 402 door, so existing `exact` clients, facilitators, and spend-cap enforcement see the negotiated price without a new settlement mechanism.

c05. A second review round on #4710's reference implementation found the buyer binding the spec requires is not actually checked by `verify_payment`/redemption code, so anyone holding a quote id could redeem another buyer's negotiated agreement at their price — an implementation gap the spec prose does not yet cover.

c06. Agentic Commerce Protocol issue #342 shows that Delegate Authentication's idempotency rules (409 on key-reuse-with-different-body) predate SEP #120, which rewrote idempotency for Checkout and Delegate Payment to split that case into 422 (stop) vs. 409 (retry) — so a provider sharing one idempotency middleware across all three ACP APIs can return a response that fails Delegate Authentication's own schema.

c07. mppx issue #1553 reports that `tempo.session` cannot attribute a payment to its payer when the access key that signed it was authorized by a TIP-1166 configurable account, because the payer-resolution helper (`verifiedSigner`) only recognizes `secp256k1`, `p256`, and `webAuthn` credentials — causing sponsorship and credential-source checks to reject or silently skip these payments.
