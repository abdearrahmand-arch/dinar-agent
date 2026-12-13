# Dinar Agent

AI sales agent for WhatsApp, Instagram, Facebook and Gmail — with a Dinar-branded, human-in-the-loop dashboard for reviewing, editing, approving and rejecting every reply before it sends.

**Live site:** https://dinar-agent.amplify.app
**Source:** https://github.com/abdearrahmand-arch/dinar-agent

Dinar Agent is a single-page app (`index.html`, no build step) that brings four inboxes into one place, drafts an AI reply for every incoming message, and never sends anything until a person approves it.

## Channels

- **WhatsApp** — customer chats with AI-drafted replies
- **Instagram** — DMs and post comments
- **Facebook** — Messenger and post comments
- **Gmail** — email threads with AI drafts

## What's inside

- **Approval queue** — every AI draft waits for a human. Approve, edit, reject, or send as-is.
- **Auto-reply rules** — per channel, per category, per keyword, with a confidence threshold (default 85%).
- **Autopilot** — scheduled and autonomous replies that stay off until you turn them on.
- **Knowledge base** — products, prices and FAQs the AI answers from, with document upload.
- **Catalogue & checkout** — product catalogue, cart, shipping tiers, promo codes, order tracking and refunds.
- **CRM** — customer list, segments, tags, sentiment, and a full audit log of every action.
- **Analytics** — channel volume, response times, approval rates and sales.
- **Team & permissions** — roles for owners, admins, managers, agents and viewers.
- **Settings** — store, languages (English, French, Arabic, Darija), currency and reply language.

## Quick start

```bash
git clone https://github.com/abdearrahmand-arch/dinar-agent.git
cd dinar-agent
```

Then open `index.html` in a browser, or serve the folder with any static host. The live deployment is hosted on AWS Amplify at https://dinar-agent.amplify.app.

> **Demo note:** this repository is a front-end demo. Channel inboxes, AI replies and payments are simulated with seeded sample data — no real customer messages are sent or received, and no real API keys are stored in this repository.

## Project structure

```
dinar-agent/
├── index.html   # the whole app — markup, styles and logic
├── README.md    # this file
└── LICENSE      # GNU Affero General Public License v3.0
```

## Attribution & licence

Dinar Agent is a modified version of **Sellbird** (https://github.com/Rohith2007/sellbird) by **Rohith2007**, originally released under the **GNU Affero General Public License v3.0 (AGPL-3.0)**. All credit for the original work goes to its author. The original copyright and licence notices are retained, and the full AGPL-3.0 text is included in [LICENSE](LICENSE).

In accordance with the AGPL-3.0, Dinar Agent is also released under the **AGPL-3.0**: you may use, study, share and modify it, provided derivative works stay under the same licence and corresponding source is made available to users who interact with it over a network.

### Changes made for Dinar Agent

- Rebranded throughout from Sellbird to **Dinar Agent** (title, logo, headings, copy and metadata)
- Dinar visual identity: deep green / gold palette and updated typography
- Replaced the sample store data with Dinar products, pricing in Moroccan dirham (MAD), and Moroccan shipping tiers
- Added English / French / Arabic / Darija language options and reply-language settings
- Added an Open Source & Credits section linking to this repository and the live deployment
- Removed real credentials and API keys; integrations run on seeded demo data
- Deployed as a static site on AWS Amplify

## Contributing

Issues and pull requests are welcome. By contributing, you agree your contributions are licensed under the AGPL-3.0.

## Licence

GNU Affero General Public License v3.0 — see [LICENSE](LICENSE). Based on Sellbird by Rohith2007 (https://github.com/Rohith2007/sellbird), also AGPL-3.0.
