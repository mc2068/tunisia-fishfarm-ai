# 0013. Personal data lives in a separate contact directory

- **Status:** Accepted
- **Date:** 2026-12-06
- **Decided in:** [Choose serving, storage, hosting and observability](https://github.com/mc2068/tunisia-fishfarm-ai/issues/14)

## Context

Tunisia's Loi organique 2004-63 treats storing personal data abroad as a transfer. A transfer needs an adequacy test (art. 51) and INPDP authorisation (art. 52) ([serving-storage-hosting.md §3.4](../research/serving-storage-hosting.md)). No hosting option researched has a Tunisian region, so the backend VM ([ADR 0015](0015-one-vm-with-docker-compose.md)) is abroad.

The personal data in this system is small and well defined:

- the **Farm manager**'s and the **Backup contact**'s names and phone numbers;
- the text of their WhatsApp messages to the **Liaison**.

Everything else is not personal data: readings, anomalies, investigations, evidence, verdicts and official notices.

[ADR 0005](0005-pseudonymise-prompts-at-the-provider-boundary.md) already replaces names, phone numbers and farm names with stable opaque ids, such as `person:3f9a`, before any prompt. What a real deployment needs for compliance is still under *Not yet specified* on the map.

## Options considered

1. **A separate contact directory.**
   - One database schema holds every name, phone number and message text, behind its own database role.
   - Every other table refers to people only by the opaque ids of ADR 0005.
   - Only the messaging layer and the pseudonymisation module may read the directory.
2. **Personal data in the domain tables.** Names and numbers sit on the farm and alert rows directly. Queries are simpler, but personal data spreads into every table, export, backup and trace. It could not later be locked down or moved on its own.
3. **A separate database, or a host in Tunisia, from the start.** This is the strongest isolation. But a second database to run, before there is any real farm manager, is out of proportion for the prototype.

## Decision

**Option 1.**

- **The `directory` schema** holds:
  - people (opaque id, name, role);
  - contact points (phone number, WhatsApp id);
  - farm display names;
  - the raw text of inbound and outbound messages.
- **Everything else holds only opaque ids.** Investigations, verdicts, alerts, events and traces carry ids, never names or numbers. An alert records "sent to `person:3f9a`"; the messaging layer resolves the number at send time.
- **A dedicated database role** reads the directory. The API's general role cannot, and only the messaging and pseudonymisation code use the directory role.
- **Message text** is stored in the directory. The liaison's investigation-facing records keep the classified intent and the alert it refers to ([ADR 0009](0009-intent-routed-liaison.md)).
- **In the prototype, the only person in the directory is the owner,** as farm manager and backup contact for every simulated farm.

## Consequences

- One place to audit, export, erase or encrypt personal data. A real deployment could move just this schema to a Tunisian host, while the time series and the agent stay where they are.
- Pseudonymisation becomes a lookup in one schema. A test can assert that no table outside `directory` contains a fixture phone number or name.
- Joins that show a name next to a verdict, for example in a dashboard, go through an endpoint allowed to resolve ids. The public demo never shows real names.
- This still is not compliance. INPDP declaration and authorisation, and the art. 22 residency condition, remain open for any real deployment.

## In brief

Personal data is three small things: names, phone numbers and message text. So they are kept in one schema behind their own database role, and everything else refers to people by the same opaque ids that the prompts already use. That keeps the exposure in one auditable place, and leaves a real deployment the option of moving only the directory to Tunisia.
