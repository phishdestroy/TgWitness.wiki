<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/casework-handbook-mobile-static.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/casework-handbook-static.svg">
  <source media="(max-width: 640px)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/casework-handbook-mobile.svg">
  <img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/casework-handbook.svg" width="1440" alt="TgWitness — Work the case. Keep the record. An illustrated sequence follows a captured message, its edit and the retained record.">
</picture>

# The investigation handbook

**From your first capture to a verifiable handoff.** Pick a path below, work with
the record, and keep the checks alongside the conclusions.

[Explore the demo](https://phishdestroy.github.io/TgWitness/demo/) · [Start your first case](https://github.com/phishdestroy/TgWitness/wiki/Getting-Started) · [How the record works](https://github.com/phishdestroy/TgWitness/blob/main/docs/HOW-IT-WORKS.md) · [Project](https://github.com/phishdestroy/TgWitness/blob/main/README.md)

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

<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-handbook-mobile-static.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-handbook-static.svg">
  <source media="(max-width: 640px)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-handbook-mobile.svg">
  <img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-handbook.svg" width="1200" alt="Set up your workspace, work a case and keep the investigation running.">
</picture>

<p align="center">
  <a href="https://github.com/phishdestroy/TgWitness/wiki/Getting-Started"><img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-button-accounts.svg" height="34" alt="Get started and connect your account"></a>
  <a href="https://github.com/phishdestroy/TgWitness/wiki/Investigations"><img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-button-investigate.svg" height="34" alt="Investigation guide"></a>
  <a href="https://github.com/phishdestroy/TgWitness/wiki/Server-and-Docker"><img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-button-maintain.svg" height="34" alt="Server and Docker deployment"></a>
</p>

<details>
<summary><strong>All operating guides</strong> — connections, deployment, recovery and troubleshooting</summary>

| Connect & deploy | Preserve & verify | Find an answer |
| --- | --- | --- |
| [Proxies and connection routes](https://github.com/phishdestroy/TgWitness/wiki/Proxies) | [Witness and Proof](https://github.com/phishdestroy/TgWitness/wiki/Witness-and-Proof) | [Troubleshooting](https://github.com/phishdestroy/TgWitness/wiki/Troubleshooting) |
| [Servers and Docker](https://github.com/phishdestroy/TgWitness/wiki/Server-and-Docker) | [Backup and recovery](https://github.com/phishdestroy/TgWitness/wiki/Backup-and-Recovery) | [Frequently asked questions](https://github.com/phishdestroy/TgWitness/wiki/FAQ) |
| [Hardened deployment](https://github.com/phishdestroy/TgWitness/blob/main/docs/HIGH-ASSURANCE.md) | [S3 off-site copy](https://phishdestroy.github.io/TgWitness/docs/exports/#s3) | [Glossary](https://github.com/phishdestroy/TgWitness/wiki/Glossary) |

</details>

<picture><source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-divider-static.svg"><img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-divider.svg" width="1200" height="28" alt=""></picture>

## Understand the evidence

<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/casework-chain-mobile-static.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/casework-chain-static.svg">
  <source media="(max-width: 640px)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/casework-chain-mobile.svg">
  <img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/casework-chain.svg" width="1200" alt="Captured events link through SHA-256 hashes and carry Ed25519 signatures. Verify the record against a separately trusted key.">
</picture>

[The evidence model and formulas](https://github.com/phishdestroy/TgWitness/blob/main/docs/HOW-IT-WORKS.md) · [Interactive explanation](https://phishdestroy.github.io/TgWitness/docs/concepts/)

## Read this before connecting

> **Ethical Notice & Historical Continuity**
> [Read the complete author statement](https://github.com/phishdestroy/TgWitness/wiki/Operator-Incompatibility): our
> statement on Taylor Wessing PartG mbB — German core, Hamburg office.

TgWitness is [MIT-licensed](https://github.com/phishdestroy/TgWitness/blob/main/LICENSE). Our
[position on Taylor Wessing](https://github.com/phishdestroy/TgWitness/blob/main/docs/TAYLOR-WESSING-EXCLUSION.md) is a statement, not a licence condition.

Use a dedicated account you can afford to lose. A Telegram session grants access to that account; keep sessions, panel tokens and keys private. Local message content and attachments need disk encryption if you require protection at rest.

A signature establishes integrity relative to a trusted key. It does not prove that Telegram created a message, that collection was complete, or that an operator could not fabricate a journal.

## Project and help

[Project overview](https://github.com/phishdestroy/TgWitness/blob/main/README.md) · [Complete project guide](https://github.com/phishdestroy/TgWitness/blob/main/docs/PROJECT-GUIDE.md) · [Technical documentation](https://github.com/phishdestroy/TgWitness/blob/main/docs/README.md) · [Verification record](https://github.com/phishdestroy/TgWitness/blob/main/docs/VERIFICATION.md) · [Get help](https://github.com/phishdestroy/TgWitness/blob/main/.github/SUPPORT.md) · [Contribute](https://github.com/phishdestroy/TgWitness/blob/main/.github/CONTRIBUTING.md) · [Report a vulnerability](https://github.com/phishdestroy/TgWitness/blob/main/.github/SECURITY.md)

UI labels in this wiki follow the English interface. Labels may differ between releases.
