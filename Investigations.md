<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/wiki-investigations-mobile-static.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/wiki-investigations-static.svg">
  <source media="(max-width: 640px)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/wiki-investigations-mobile.svg">
  <img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/wiki-investigations.svg" width="1200" alt="Follow the connections. Search across chats and return to the source records.">
</picture>

# Investigations across chats

**02 · INVESTIGATE AND EXPORT** · [All guides](https://github.com/phishdestroy/TgWitness/wiki/Home) · [Get help](https://github.com/phishdestroy/TgWitness/blob/main/.github/SUPPORT.md)

<details>
<summary>On this page</summary>

- [Set up the case](#set-up-the-case)
- [Keep a source register](#keep-a-source-register)
- [Follow changes and connections](#follow-changes-and-connections)
- [Organize and review on Case Board](#organize-and-review-on-case-board)
- [Record deliberate actions](#record-deliberate-actions)
- [Work with the saved archive](#work-with-the-saved-archive)
- [Hand over the case](#hand-over-the-case)

</details>

One dedicated account, one clear question. Keep what you saw, what you think it means
and what's still open apart from each other.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-feature-investigate-static.svg"><img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-feature-investigate.svg" width="420" alt="Illustrated workflow: follow a shared lead to its source records."></picture></p>

## Set up the case

1. Write down the question, the time range and which sources you want.
2. Set the scope in **Sources**. Whole-account only if everything on that account belongs to the case.
3. Check settings for outgoing messages, bots, attachments and events.
4. Start observation and note the time.
5. Save chat histories where you need earlier context.

## Keep a source register

For every source: workspace, numeric chat ID, title/username, why it's in, how and when
it was collected, plus access changes and gaps. The numeric ID survives renames.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-divider-static.svg"><img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-divider.svg" width="1200" height="28" alt=""></picture>

## Follow changes and connections

In **Journal** search **All sources**, open a hit and note its workspace, chat ID, message
ID, sequence and hash. Compare versions in **Chats**.

People profiles (opt-in per chat) show names, who replies to whom, mentions and other chats
where the same Telegram ID wrote. Open the cited records before calling anything a finding.

| Match | What it means |
| --- | --- |
| Same numeric sender ID | Same Telegram account |
| Same URL or wallet | Same string in both records; who owns it is another question |
| Same attachment SHA-256 | Same file bytes |
| Similar name or avatar | A lead, nothing more |

## Organize and review on Case Board

**Investigation → Case Board** (Standard or Expert mode). Make a collection for the case,
then hit **To board** (or **B**) on a journal record or chat message. Select text for
**Highlight → board**, Shift-click two messages for **Slice between**, or save the current
Journal filters as a slice.

Sort cards, discuss in threads, set statuses. Every change is a signed revision.
**Presentation** walks through cards without edit controls. Board rights are set in [Access](https://github.com/phishdestroy/TgWitness/wiki/Access).

Team notes have their own signed history and never mix with Telegram observations. Reports
label them as team notes. Details: [Case Board](https://github.com/phishdestroy/TgWitness/blob/main/docs/CASE-BOARD.md).

## Record deliberate actions

From the panel you can preview and join links, send messages and press bot buttons. These
are real actions by the selected account and they're journaled with their results.

If an outcome is unknown, check before retrying. Button presses in another Telegram app
aren't visible to the collector. Payments, phone/location and web apps aren't supported.

<picture><source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-divider-static.svg"><img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-divider.svg" width="1200" height="28" alt=""></picture>

## Work with the saved archive

**Ask the archive** searches saved records and can ask AI. MCP, OCR/transcription and
webhooks: [Archive and integrations](https://github.com/phishdestroy/TgWitness/wiki/Archive-and-Integrations).

## Hand over the case

A timeline citing saved records (source time and observed time), the source register, scope
changes, gaps, signed ZIPs, history exports, checkpoints and fingerprints.

**Exports → Configure and preview** lets you pick the data, design, contents and findings,
optionally with Case Board items. [Report studio](https://github.com/phishdestroy/TgWitness/blob/main/docs/CASE_REPORTS.md) has eight designs.
For a trimmed copy use the handover controls.

**Accounts → group → Export group** bundles all accounts' signed exports with a signed file
list. Keep each workspace's fingerprint with its records.

**Next:** [Case Board](https://github.com/phishdestroy/TgWitness/blob/main/docs/CASE-BOARD.md) · [Report studio](https://github.com/phishdestroy/TgWitness/blob/main/docs/CASE_REPORTS.md) · [Exports](https://github.com/phishdestroy/TgWitness/wiki/Exports-and-Verification) · [Worked cross-chat case](https://github.com/phishdestroy/TgWitness/blob/main/docs/INVESTIGATION.md)
