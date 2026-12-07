# Claims

c01. OpenAI, Nvidia, Microsoft, and Notion published a joint letter on December 7, 2026 committing to expand support for standards that let AI agent skills, plugins, instructions, and knowledge bases move between different agents/platforms, built on top of MCP, AGENTS.md, Agent Skills, and Agent Plugins — but the letter contains no spec, no repo, and no governance structure, only an invitation for others to join.

c02. The letter's own text treats "private" agent data (conversation history, memory, personalization) as only softly out of scope — it says users "may reasonably expect" it to stay private, not that the group commits to excluding it — leaving room for that boundary to move as the standards get written.

c03. A single GitHub user (StevenMih) opened near-identical "evidence links" proposals in the Agentic Commerce Protocol (ACP #340) and Universal Commerce Protocol (UCP #1203) repos on the same day (December 6, 2026), explicitly cross-linking them and backing both with the same third-party record format (Agent Action Capsule / action-state-group), making this a coordinated push by one outside party to seed the same record format into two competing protocols rather than independent convergence.

c04. Neither the ACP nor the UCP evidence-links proposal has a maintainer response as of this brief; both are open, community-commented only, which means the record format on offer is still a pitch, not anything either protocol has adopted.

c05. OpenAI's Agents SDK v1.0.0-alpha.5 (released December 7, 2026) adds an opt-in `inherit_env="all"` setting that lets a sandboxed command read the executor's full environment (explicitly flagged by OpenAI as appropriate only when a tool's credentials may need to be read) — a loosening of a sandbox default the same week this beat's prior brief described OpenAI and Google as both tightening agent sandboxing in lockstep.
