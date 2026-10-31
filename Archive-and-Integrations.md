# Work the archive

**Find the message. Check the source. Build the case.**

[Interactive guide](https://phishdestroy.github.io/TgWitness/docs/archive/) · [Investigations](https://github.com/phishdestroy/TgWitness/wiki/Investigations) · [Export and verify](https://github.com/phishdestroy/TgWitness/wiki/Exports-and-Verification)

These features are in the current `main` branch. Use a source checkout; the 0.7.0
portable preview predates them.

## Bring in the history

In **Sources → Chats in scope**, review enabled chats, start observation and
choose **Load full history**. Pause or resume as needed. After a restart, resume explicitly.
Check each source and the attachment queue, then keep the signed progress report.
[History guide](https://github.com/phishdestroy/TgWitness/blob/main/docs/HISTORY.md).

## Search and review

Open **Journal** to search saved records and filter by source, event type or
period. Search is local. Open the records behind the results.

For optional AI analysis, enable and configure a provider in **Integrations**,
then open **Ask the archive**. Choose chats and a period, review **Data sent to
the model**, remove unwanted excerpts and approve the request. Check citations
before saving a report. Your notes and revisions stay separate from captured events.
[Analysis and reports](https://github.com/phishdestroy/TgWitness/blob/main/docs/ANALYSIS.md).

## Connect your tools

| Task | Where | Guide |
| --- | --- | --- |
| Read the archive from an AI client | **Integrations → MCP** | [Scoped access and client setup](https://github.com/phishdestroy/TgWitness/blob/main/docs/MCP.md) |
| Recognize saved images or audio | **Recognize attachment** on a `media.saved` record | [Local OCR / transcription](https://github.com/phishdestroy/TgWitness/blob/main/docs/MEDIA-ANALYSIS.md) |
| Send events to another service | **Integrations → Outgoing webhooks** | [HMAC, retries and n8n](https://github.com/phishdestroy/TgWitness/blob/main/docs/WEBHOOKS.md) |

MCP is served at the panel's `/mcp` route. Choose a client, permitted tools,
workspaces and expiry in Integrations; copy the shown-once token and config.
**Check connection** reports the protocol and tools without reading messages.
Setup drafts survive background refreshes. Use `TGWITNESS_MCP_TOKEN` for the
`tgwitness.mcp_server` stdio bridge. The panel provides an exact install command
if the optional SDK is missing. [Installation and client setup](https://github.com/phishdestroy/TgWitness/blob/main/docs/MCP.md).

OCR/transcription needs the local Docker worker.
Webhook receivers verify the signature and deduplicate `event_id` before acting.

## Hand over the case

Save the analytical report beside the signed evidence ZIP. The report contains
your conclusions and source references; the ZIP contains the record to verify.
[Verification steps](https://github.com/phishdestroy/TgWitness/wiki/Exports-and-Verification).
