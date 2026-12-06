# Uncertainties — ai-agent-brief-2026-12-07

- **arl-escrow is a self-interested proposal, not a Foundation decision.**
  The account that opened issue 4593 (`armanalabsai`) runs the only live
  deployment of the scheme (arlcoin.io) and is asking the working group to
  standardize it. "Jobs have completed end to end on mainnet" is the
  proposer's own claim, with no independent audit or third-party usage cited.
  Treat as vendor-stated until a Foundation maintainer or an unaffiliated
  integrator confirms it.
- **The "two frameworks converge" reading (c01) is this brief's inference,
  not something either vendor said.** OpenAI's and Google's release notes
  don't reference each other or frame their changes as answering the same
  problem; grouping them as one trend is an editorial judgment about what the
  changelogs have in common; next week's releases from either project could
  just as easily cut against it.
- **The planted-payee numbers (c03) come from the threat's own reporters**,
  who are also active contributors proposing the mitigation it argues for.
  The on-chain transaction hashes are independently checkable (and this brief
  spot-checked the methodology description, not the raw dataset), but the
  123,432 figure itself is self-reported, not independently audited.
- **Whether planted payees have caused real financial loss is still an open
  question.** The source reports exactly two successful payments to a planted
  address, totaling $60, out of 123,432 attempts — evidence the attack is
  mostly a griefing/data-poisoning vector against future safeguards rather
  than a live drain today, but that reading could change if the WG's fuller
  dataset (not shown in the issue) says otherwise.
