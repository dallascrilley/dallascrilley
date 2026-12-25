# Dallas Crilley

I connect a company's CRM, billing and operations systems, and automate the manual work between them. Mostly Python, TypeScript and SQL.

Since 2018 I've done that at Real News Public Relations, a PR and podcast company in Dallas. I'm looking for a business systems, integrations or internal automation role in Dallas-Fort Worth, or remote in the US.

[dallascrilley.com](https://dallascrilley.com) · [LinkedIn](https://www.linkedin.com/in/dallascrilley) · dallas@dallascrilley.com

## Work I can walk you through

**Meter** moves telecom usage from Intermedia into ConnectWise invoices. It shows a preview of every change before it writes one. A December 2025 audit across 202 accounts caught a bug before the next invoices went out.

**Throughline** pulls QuickBooks, Copper, Basecamp, PandaDoc, Acuity and Airtable into one client record in Postgres.

Both are private company systems. The first two repos below are small public versions of the same ideas.

## Code you can read

| Repo | The problem it works on |
| --- | --- |
| [reconciler](https://github.com/dallascrilley/reconciler) | Invoices that don't match the contract. It finds the difference, proposes a fix, and waits for a person to approve it. |
| [throughline-connector-kit](https://github.com/dallascrilley/throughline-connector-kit) | Syncing several vendor APIs without rewriting the sync logic for each one. |
| [ukg-payroll-register](https://github.com/dallascrilley/ukg-payroll-register) | Payroll and time punches that disagree, across 8 made-up restaurants. |
| [q2see-demo](https://github.com/dallascrilley/q2see-demo) | Signed contracts that never got invoiced, found from a CRM export. |
| [intune-why](https://github.com/dallascrilley/intune-why) | A long list of noncompliant devices, and which few fixes clear most of them. |

These all run on synthetic data. Short on time? Start with [the reconciler's detection rules](https://github.com/dallascrilley/reconciler/blob/main/src/findings/detectors.ts). It's one file, 164 lines.

## How I use AI

I build with coding agents, mainly Claude Code, Codex and Cursor, and they write much of the code here. I pick the problem, set the rules, review the result and own what ships. Ask me about any file.
