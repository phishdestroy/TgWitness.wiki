<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/tgwitness-investigation-mobile-static.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/tgwitness-investigation-static.svg">
  <source media="(max-width: 640px)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/tgwitness-investigation-mobile-animated.svg">
  <img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-investigation-animated.svg" width="1376" alt="TgWitness — Follow the trail. Preserve the evidence. Sources connect to a case file; captured records are preserved and a signed handoff is prepared. Illustrated workflow with fictional records.">
</picture>

# The investigation handbook

**From your first capture to a verifiable handoff.** Pick a path below, work with
the record, and keep the checks alongside the conclusions.

[Explore the demo](https://phishdestroy.github.io/TgWitness/demo/) · [Start your first case](https://github.com/phishdestroy/TgWitness/wiki/Getting-Started) · [Films & animations](https://github.com/phishdestroy/TgWitness/blob/main/docs/SHOWCASE.md) · [Project](https://github.com/phishdestroy/TgWitness/blob/main/README.md)

## Your first investigation

1. **Set up** — [connect a dedicated account](https://github.com/phishdestroy/TgWitness/wiki/Accounts).
2. **Observe** — [choose your sources and capture scope](https://github.com/phishdestroy/TgWitness/wiki/Collection).
3. **Investigate** — [trace the saved records across conversations](https://github.com/phishdestroy/TgWitness/wiki/Investigations).
4. **Hand over** — [export the record and verify it](https://github.com/phishdestroy/TgWitness/wiki/Exports-and-Verification).

**First successful check:** a test message from a chat you control appears in the
journal; its captured edit becomes another version; its deletion notice leaves
the captured content available. Verify the signed export as well. This checks
that sequence, not every possible Telegram event.

## Keep the investigation running

| Connect & deploy | Preserve & verify | Find an answer |
| --- | --- | --- |
| [Proxies and connection routes](https://github.com/phishdestroy/TgWitness/wiki/Proxies) | [Witness and Proof](https://github.com/phishdestroy/TgWitness/wiki/Witness-and-Proof) | [Troubleshooting](https://github.com/phishdestroy/TgWitness/wiki/Troubleshooting) |
| [Servers and Docker](https://github.com/phishdestroy/TgWitness/wiki/Server-and-Docker) | [Backup and recovery](https://github.com/phishdestroy/TgWitness/wiki/Backup-and-Recovery) | [Frequently asked questions](https://github.com/phishdestroy/TgWitness/wiki/FAQ) |
| [Hardened deployment](https://github.com/phishdestroy/TgWitness/blob/main/docs/HIGH-ASSURANCE.md) | [S3 off-site copy](https://phishdestroy.github.io/TgWitness/docs/exports/#s3) | [Glossary](https://github.com/phishdestroy/TgWitness/wiki/Glossary) |

## Understand the evidence

<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/case-chain-mobile-static.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/evidence-chain-static.svg">
  <source media="(max-width: 640px)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/case-chain-mobile.svg">
  <img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-evidence-chain-animated.svg" width="1200" alt="Captured events link through SHA-256 hashes and carry Ed25519 signatures. Verify the record against a separately trusted key.">
</picture>

[The evidence model and formulas](https://github.com/phishdestroy/TgWitness/blob/main/docs/HOW-IT-WORKS.md) · [Interactive explanation](https://phishdestroy.github.io/TgWitness/docs/concepts/) · [All films and diagrams](https://github.com/phishdestroy/TgWitness/blob/main/docs/SHOWCASE.md)

## Read this before connecting

> **NOTICE — Operator Incompatibility**
> [Read the complete project notice](https://github.com/phishdestroy/TgWitness/wiki/Operator-Incompatibility): our
> statement on Taylor Wessing PartG mbB — German core, Hamburg office.

TgWitness is [MIT-licensed](https://github.com/phishdestroy/TgWitness/blob/main/LICENSE). Our
[position on Taylor Wessing](https://github.com/phishdestroy/TgWitness/blob/main/docs/TAYLOR-WESSING-EXCLUSION.md) is a statement, not a licence condition.

Use a dedicated account you can afford to lose. A Telegram session grants access to that account; keep sessions, panel tokens and keys private. Local message content and attachments need disk encryption if you require protection at rest.

A signature establishes integrity relative to a trusted key. It does not prove that Telegram created a message, that collection was complete, or that an operator could not fabricate a journal.

## Project and help

[Project overview](https://github.com/phishdestroy/TgWitness/blob/main/README.md) · [Complete project guide](https://github.com/phishdestroy/TgWitness/blob/main/docs/PROJECT-GUIDE.md) · [Technical documentation](https://github.com/phishdestroy/TgWitness/blob/main/docs/README.md) · [Verification record](https://github.com/phishdestroy/TgWitness/blob/main/docs/VERIFICATION.md) · [Get help](https://github.com/phishdestroy/TgWitness/blob/main/.github/SUPPORT.md) · [Contribute](https://github.com/phishdestroy/TgWitness/blob/main/.github/CONTRIBUTING.md) · [Report a vulnerability](https://github.com/phishdestroy/TgWitness/blob/main/.github/SECURITY.md)

UI labels in this wiki follow the English interface. Labels may differ between releases.
