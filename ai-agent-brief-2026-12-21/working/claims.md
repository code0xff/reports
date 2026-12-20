# Claims

c01. Stripe is testing a referral-fee mechanism (0–50%, two decimal places) that lets an AI shopping agent or marketplace attach a percentage fee to a Shared Payment Token purchase, moving agent-driven commerce from a pure checkout facilitator toward a commission-taking intermediary — but only in private preview, with refunds/disputes not reversing the fee.

c02. Sui's Agent Payments product has moved from an invite-only/testnet posture to a mainnet public beta that needs no signup, built on x402 and MPP schemes, with onchain-enforced spending grants (budget, per-payment cap, expiry) rather than per-payment human approval — shifting the trust boundary from "agent asks each time" to "owner sets a grant once."

c03. A multi-week x402 Bazaar discovery bug (resources settling but never appearing in the catalogue) got a partial resolution this week: one real cause (a header/body split that silently dropped the `extensions.bazaar` field from the canonical `PAYMENT-REQUIRED` header) was found and fixed by a facilitator operator, while a second, more consequential cause — catalog listing appears gated on an undocumented post-settlement follow-up request that can itself fail — remains an open hypothesis nobody operating the Bazaar has confirmed.

c04. (why it matters) The pattern across all three items is that the parts of this beat that move money keep shipping as working, if narrow, infrastructure, while the parts that would let a third party verify a transaction or a listing behaved as documented keep surfacing as debuggable, undocumented behavior that outside contributors have to reverse-engineer rather than a committed spec guarantee.
