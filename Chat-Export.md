<picture>
  <source media="(max-width: 640px) and (prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/wiki-chat-export-mobile-static.svg">
  <source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/wiki-chat-export-static.svg">
  <source media="(max-width: 640px)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/wiki-chat-export-mobile.svg">
  <img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/wiki-chat-export.svg" width="1200" alt="Take the chat with you. Visible history, readable offline, in a signed archive.">
</picture>

# Export one chat

**02 · INVESTIGATE AND EXPORT** · [All guides](https://github.com/phishdestroy/TgWitness/wiki/Home) · [Get help](https://github.com/phishdestroy/TgWitness/blob/main/.github/SUPPORT.md)

<details>
<summary>On this page</summary>

- [Choose and export](#choose-and-export)
- [Choose the right kind of history](#choose-the-right-kind-of-history)
- [Verify and hand over](#verify-and-hand-over)

</details>

Saves what your account can see in a chat as a signed archive, with a readable
`chat.html` and a `chat.json` for tools.

<p align="center"><picture><source media="(prefers-reduced-motion: reduce)" srcset="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-feature-export-static.svg"><img src="https://github.com/phishdestroy/TgWitness/wiki/assets/presentation/readme-feature-export.svg" width="420" alt="Chat history becomes a signed HTML and JSON export."></picture></p>

## Choose and export

1. Pick the workspace and open **Chats**.
2. Open the chat, **Export chat** (or **Sources → Full chat export → Export full chat**).
3. Wait for it to finish and save the archive.
4. Keep the original. Unpack a copy, `chat.html` to read offline, `chat.json` for analysis.

The account needs access to the chat, private chats work too. One export per chat; for a
whole account use [account export](https://github.com/phishdestroy/TgWitness/blob/main/docs/ACCOUNT-EXPORT.md).

## Choose the right kind of history

| Your task | Use |
| --- | --- |
| Read a chat offline | **Full chat export** |
| Pull history of enabled sources into the journal | **Sources → Load full history** ([guide](https://github.com/phishdestroy/TgWitness/blob/main/docs/HISTORY.md)) |
| Grab recent messages into the journal | **History snapshot** |
| Catch edits and deletions as they happen | **Start observation** |
| Hand over observations, media and verification data | **Signed evidence ZIP** in Exports |

A chat export doesn't fill the journal or people profiles, and it can't bring back
messages or versions Telegram no longer returns.

## Verify and hand over

Use a verifier you trust and a key fingerprint you kept separately. Details in
[export and verification](https://github.com/phishdestroy/TgWitness/wiki/Exports-and-Verification).

For a multi-chat case keep each export next to your source register and timeline, and keep
"sent at" and "collected at" apart.

**Continue:** [Work a case](https://github.com/phishdestroy/TgWitness/wiki/Investigations) · [Verify a handoff](https://github.com/phishdestroy/TgWitness/wiki/Exports-and-Verification)
