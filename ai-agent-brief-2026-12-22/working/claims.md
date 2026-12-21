# Claims

c01. Amazon's integration with Instinct lets Instinct's agent browse and recommend from Amazon's catalog via Amazon's Shopping MCP, but routes checkout to Alexa for Shopping rather than letting Instinct complete the purchase itself — matching the pattern Amazon set by blocking Meta's Muse from checking out directly in September.

c02. Earendil's $25M seed and the release of Pi Roam move its "agent harness" business (Pi) toward a multi-user runtime where agents can be prompted into throwaway, shared software rather than just coding tasks — a different bet than single-user coding-agent tooling.

c03. A vendor's own traffic data (x402-tools.com) shows that being listed in an x402 Bazaar-style catalog does not translate into paid usage: the large majority of catalog traffic is other software probing the price and leaving, not agents completing payment. This is vendor-reported, single-source, and should be read as illustrative rather than representative of the whole Bazaar.

c04. Google's A2UI decision-model extension replaces some of an LLM's implicit UI choices (whether to show a screen, which component, which layout) with a constrained classifier that can only select from a fixed option set — intended to make agent-rendered UI more predictable and auditable than free-form LLM generation, at the cost of only working within a predefined component catalog.

c05. (why it matters) Across all three items this week, the industry is drawing a harder line between what an agent can *see or suggest* and what it can *execute unsupervised* — Amazon gates the irreversible step (payment) behind its own surface, A2UI gates the irreversible step (rendering) behind a fixed option set, and the Bazaar data shows that even when an agent *can* act, most don't advance past looking.
