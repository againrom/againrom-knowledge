# AGENTS.md — knowledge

This repository is a published snapshot of research on Rage of Mages 1 and selected Rage of Mages II formats and
behaviour: claim files under `claims/`, format pages under `formats/`, and a claim-reading tool. Each snapshot is
exported from the upstream research source; this file is the whole rule set for working here.

## Reading

- Read one claim with `go run ./tools/claim <ID>` and cite the claim ID, its confidence and the clause you rely on.
  Do not cite a remembered paraphrase.
- Confidence is part of the claim: High, Medium and Unknown mean what [METHODS.md](METHODS.md) states. Do not raise
  a confidence or drop an Unknown when you quote or summarise.
- Aliases such as `R0001` and `L00001` only link statements about the same routine or location. They are not
  addresses in any executable.

## Changing

- Claim files and format pages are generated: a hand edit is undone by the next snapshot. A factual correction goes
  through an issue as [CONTRIBUTING.md](CONTRIBUTING.md) describes, naming the claim ID, the clause and the version
  read.
- Publication wording, reader fixes and tooling may be proposed here; run the checks CONTRIBUTING.md names first.
- Never add a game asset, install byte, save, executable code or decompiled text, and no material whose licence does
  not admit it ([THIRD_PARTY.md](THIRD_PARTY.md), [PUBLICATION.md](PUBLICATION.md)). Test data is synthetic and says so.
- Nothing in a commit, issue or file names the tool, model or vendor that produced it.

## Prose

Write in English. Lead with the result; state facts directly with exact counts, IDs and confidence. Separate
observation, inference and Unknown. A negative says what was searched and over which population.
