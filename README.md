# Dinar Agent

**An AI sales agent by Dinar Agency — it finds the companies that need what you sell, the person who decides, and a checked email, then writes each one a personal cold email. Nothing goes out until you approve it.**

**Live preview:** https://dinar-agent.amplify.app
**Source:** https://github.com/abdearrahmand-arch/dinar-agent

> ## Attribution — read this first
>
> **Dinar Agent is a modified fork of [Sellbird](https://github.com/ethanplusai/sellbird) (formerly Harvey), created by ethanplusai and its contributors.**
> The upstream project is licensed under the **GNU Affero General Public License v3.0 (AGPL-3.0)**, and so is this fork.
> Upstream source: <https://github.com/ethanplusai/sellbird>
>
> Dinar Agent is **not affiliated with, sponsored by, or endorsed by** the Sellbird project or its maintainers.
> "Sellbird" and "Harvey" are the upstream project's names and are used here only to credit the original work.
> All credit for the original platform — the pipeline, the heartbeat loop, the dashboard and the sending safeguards — belongs to the upstream authors.
> The AGPL-3.0 text is included in [`LICENSE`](LICENSE) in this repository. The upstream `NOTICE` file is to be copied unchanged before upstream code is ported into this repository (see the publishing checklist below).
>
> Modifications by Abderrahmane Dinar (Dinar Agency), starting 13 December 2026, are listed under [What Dinar changed](#what-dinar-changed).

---

## Status

This repository is being prepared. The branding, the interface work and the extra workspaces below were prototyped first in a standalone preview (`index.html` in this repository, live at https://dinar-agent.amplify.app); they are being ported into the fork piece by piece, and this README says which is which. Nothing here is claimed as finished before it is.

Until the rename is complete and tested, **internal package names, configuration files and the command line may still say `sellbird`** (for example `sellbird run`, `sellbird.yaml`, `SELLBIRD_HOME`). That is deliberate: renaming them blindly breaks upgrades, data folders and agent connections. They will be renamed with migrations, or kept with aliases.

## What it does

Inherited from upstream, and the reason this fork exists:

| Stage | What happens |
| --- | --- |
| **Find companies** | Businesses that match your customer, free on OpenStreetMap by default, or on a paid source you pick. Every paid search shows its cost first. |
| **Learn why they would buy** | Each company's own website is read for the buying signals you confirmed — no online booking, ads running, a role they are hiring for. No model call, no cost. |
| **Find who decides** | The owner or manager named on the company's own pages, two people per company at most. |
| **Check the address** | The company's email pattern is learned, then one address is verified. Every address is marked verified, risky/catch-all, guess or invalid — and guesses are never sent. |
| **Write and send** | A short sequence for each person, written from what was found, sent from your own Gmail, Microsoft 365 or SMTP mailbox inside your daily limit and their office hours. |
| **Handle replies** | Every reply read and sorted, answers drafted, auto-replies set aside, opt-outs honoured at once, and anything it should not answer alone handed to you. |

It runs on your own machine, on a heartbeat: every 15 minutes it wakes, checks its budget, decides what most needs doing, does it, logs it and sleeps again. It thinks through your own Claude Pro or Max plan, or a ChatGPT plan through Codex — no API key, no per-token billing.

**You approve, then it sends.** Every outgoing email waits in the Outbox for your approval until you turn autopilot on yourself, by typing the word. A pre-send check with no model involved rejects unfilled merge tags, banned phrases, overlong emails, extra links and undeliverable addresses. One command stops all sending at once.

## What Dinar changed

Changes made by Dinar Agency on top of upstream. Dates are when the work was done.

**13 December 2026 — branding and interface prototype**

- New name and identity: **Dinar Agent**, with its own eight-point star mark, deep emerald and brass palette, and Moroccan zellige geometry. The upstream bird, name and star count were removed rather than reused, and the headlines were rewritten for Dinar. Some functional wording in the preview still follows upstream behaviour closely, because that behaviour is upstream's work; it is retained under the AGPL and credited here rather than presented as Dinar's.
- The lead agent is called **Atlas**.
- **Deals** workspace: a kanban pipeline (new reply, meeting booked, proposal out, won) with values, next steps and CSV export.
- **Playbook** workspace: tone (direct, warm, very short), **email language English or French**, buying-signal switches, sequence timing, sending pace, and the catch-all policy — with a live preview and the pre-send check beside it.
- **Reply lab**: paste any reply in English or French and see how it is classified (interested, price, objection, out of office, opt-out) and what answer would be drafted.
- Visible **pre-send check** on every draft, draft filters, and one-click approval of verified drafts only.
- **People**: address filter, sorting, and a "why it scored this" breakdown for every company.
- **Calendar**: a booking page as the prospect sees it, plus a meeting prep brief.
- **Numbers**: campaigns side by side, subject-line results, and a monthly volume calculator driven by your own assumptions.
- Extra starting niches for the markets Dinar Agency sells to: restaurants and cafés, hotels and riads, real estate agencies, e-commerce stores, clinics, gyms and studios, alongside roofing and dental practices.
- French cold-email sequences, including the opt-out line.
- Published the standalone preview as `index.html` in this repository and deployed it on AWS Amplify at https://dinar-agent.amplify.app.

Planned next: porting the above into the Python dashboard, a Darija-aware reply classifier, cash-on-delivery and WhatsApp handover for Moroccan e-commerce, and the CLI rename with migrations.

## Quick start

You need:

- **Python 3.11 or newer.** macOS ships 3.9, so install 3.13 first if `python3 --version` says so.
- **Claude Pro or Max** with the CLI signed in, or a **ChatGPT plan with the Codex CLI**. This is the paid part.
- **A mailbox to send from**, ideally Google Workspace on a **separate sending domain** — never your main one. Microsoft 365 and SMTP work too.
- **Warmup on that mailbox**, two to four weeks before real volume.
- **An address checker.** Without one, found addresses are guesses and are never sent.

```bash
git clone https://github.com/abdearrahmand-arch/dinar-agent.git
cd dinar-agent
claude
```

Then ask Claude Code to set the project up for you: the repository guide turns it into the setup assistant — it checks what you have, installs what is missing, asks for what it needs and learns your product from your website.

By hand, the upstream commands still apply during the transition:

```bash
python3.13 -m venv .venv && source .venv/bin/activate && pip install -e .
cp .env.example .env
sellbird train https://your-company.com
sellbird signals --confirm free
sellbird discover
sellbird dashboard     # prints a private link to 127.0.0.1:5555
sellbird run
```

For the full documentation — how the loop works, the 29 signals, approval and sending, configuration, Docker, troubleshooting — see the upstream guides at <https://github.com/ethanplusai/sellbird>. Where this fork differs, this README says so.

## Sending responsibly

You are the sender, and your country's rules apply.

1. Buy a **separate sending domain** — never your main one.
2. Set up **SPF, DKIM and DMARC** before anything else.
3. Warm the mailbox **two to four weeks**.
4. Start at **10–20 emails a day** per inbox and add about 5 a day.
5. Stop and clean the list if bounces pass **3%**.
6. Every cold email ends with an opt-out line, honoured at once and for good.
7. Only write to businesses with a real reason to hear from you, and keep the evidence for that reason.
8. If someone asks whether they are talking to an AI, the answer is truthful. Always.

Never commit real contact data, credentials, `.env` files or your database to this repository.

## Licence and attribution

Dinar Agent is free software: you can redistribute it and/or modify it under the terms of the **GNU Affero General Public License as published by the Free Software Foundation, version 3** — see [`LICENSE`](LICENSE).

What that means in practice for this fork, and for anyone forking it again:

- **Keep the credit.** The upstream copyright and licence notices stay, in `LICENSE`, in `NOTICE`, and in the files that carry them. This attribution section stays too.
- **Keep the same licence.** Modified versions are licensed under AGPL-3.0 as a whole. You cannot relicense this code as proprietary or MIT.
- **Mark your changes.** Modified files must carry prominent notices saying that you changed them and when (AGPL-3.0, section 5a). The list under [What Dinar changed](#what-dinar-changed) is the summary; the file notices are the record.
- **Offer the source to network users.** If you run a modified version as a service that other people use over a network, those users must be offered the complete corresponding source code of your modified version, at no charge (AGPL-3.0, section 13). A public repository linked from the service is the usual way.
- **No extra restrictions, no warranty.** The software is provided "as is", without warranty of any kind.
- **Earlier Harvey code.** Upstream states that Harvey releases up to 0.3.x were released under MIT and that this code keeps its MIT notice in `NOTICE`. That notice is preserved here unchanged.
- **Names and marks.** The AGPL grants rights in the code, not in the upstream project's name or logo. That is why this fork has its own name, mark and colours, and why it does not present itself as Sellbird.
- **Affiliate links.** Upstream discloses that its TrulyInbox links are affiliate links and that the maintainer may earn a commission. If those links are kept in this fork, that disclosure is kept with them.

### Credit block

```
Dinar Agent
Copyright (C) 2026 Abderrahmane Dinar (Dinar Agency), for the modifications
described in this README.

Based on Sellbird (formerly Harvey), copyright its respective authors,
https://github.com/ethanplusai/sellbird

This program is free software: you can redistribute it and/or modify it
under the terms of the GNU Affero General Public License as published by
the Free Software Foundation, version 3 of the License.

This program is distributed in the hope that it will be useful, but
WITHOUT ANY WARRANTY; without even the implied warranty of
MERCHANTABILITY or FITNESS FOR A PARTICULAR PURPOSE. See the GNU Affero
General Public License for more details.
```

This section is a plain-language summary for contributors, not legal advice. The `LICENSE` file is what governs.

## Publishing checklist

Before any hosted version beyond the preview, and before upstream code is ported in:

- [ ] `LICENSE` and `NOTICE` copied from upstream, unchanged
- [x] Upstream repository linked at the top of this README, with the fork relationship stated
- [ ] Every modified upstream file marked with what changed and the date
- [x] No upstream logo, bird, screenshot, star count or marketing copy presented as Dinar's
- [x] No real contact data, credentials, `.env`, database or tokens in the history
- [x] Demo data invented, on `.example` or `.test` domains
- [ ] Affiliate-link disclosure kept wherever upstream links remain
- [x] If hosted for other people: a visible link to the complete corresponding source (AGPL-3.0, section 13) — the live preview links to this repository
- [x] Repository description says "fork of Sellbird, AGPL-3.0"

## Contributing

Pull requests are welcome. Keep real contact data out of the repository, mark the files you modify, and remember that contributions are licensed under AGPL-3.0. Improvements that belong upstream should also be offered to [Sellbird](https://github.com/ethanplusai/sellbird) — this fork exists because they published their work.

---

**Dinar Agent** · Dinar Agency · Based on [Sellbird](https://github.com/ethanplusai/sellbird) (formerly Harvey) · AGPL-3.0 · Not affiliated with the Sellbird project
