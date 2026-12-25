# Dallas Crilley

I find the work people do by hand between a company's systems, build the fix, and get the team using it. Mostly Python, TypeScript and SQL.

I led technology and business systems at Real News Public Relations in Dallas from 2018 to 2026, and I'm an advisor there now. I also do freelance systems integration. I'm looking for an AI automation, business systems or integrations role in Dallas-Fort Worth, or remote in the US.

[dallascrilley.com](https://dallascrilley.com) · [LinkedIn](https://www.linkedin.com/in/dallascrilley) · dallas@dallascrilley.com

## Work I can walk you through

**Meter** (freelance, 2024 to now) turns Intermedia usage reports into ConnectWise charges for a telecom reseller with hundreds of downstream customer accounts. It let the client move off its old billing system and onto ConnectWise, which wasn't practical by hand. Staff preview every change, and a retry can't bill twice.

**Throughline** pulls QuickBooks, Copper, Basecamp, PandaDoc, Acuity and Airtable into one client record in Postgres. I designed and built it at Real News.

**ScoopSeeker** matched reporters' requests for sources to PR clients. It started as an internal tool in 2023, and I released an iPhone version in 2024.

The code for these is private. The first two repos below are small public versions of ideas from Meter and Throughline.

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
