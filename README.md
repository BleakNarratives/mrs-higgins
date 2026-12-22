# Mrs. Higgins

A local sales pipeline for a one-person software business. It runs on an Android phone in Termux, or on any Linux machine with Python and bash.

It loads your product packages, routes them to sales platforms, creates Lightning invoices, follows up on pending payments, reconciles payments, writes listings with a local Ollama model, and scores which package and platform combinations get results. One shell command runs the whole pipeline and writes a timestamped log.

Author: BleakNarratives. License: MIT (see `LICENSE`).

## Requirements

- Python 3 and bash
- Pip packages as needed: `flask` for the web dashboard, `selenium` for lead scanning
- [Ollama](https://ollama.com) with a small model for listing text (default `qwen2.5:1.5b`)
- A Voltage Payments account for invoices, and LNbits for payment checks
- A Telegram bot and chat ID for payment follow-ups (optional)
- Chromium plus chromedriver for the lead scanner (optional, heavy on a phone)

## Quick start

```bash
git clone https://github.com/BleakNarratives/mrs-higgins.git
cd mrs-higgins
bash setup.sh
```

`setup.sh` makes the working folders, writes a config template, checks Python, installs and starts LNbits on port 5000, and starts Ollama.

Then open `front_desk_config.json` and fill in your values:

```json
{
  "lightning_account_id": "you@example.com",
  "lnbits_url": "http://localhost:5000",
  "voltage_api_key": "YOUR_KEY_HERE",
  "lnbits_invoice_key": "YOUR_KEY_HERE"
}
```

Do not commit this file. It is already in `.gitignore`.

```bash
# Check what needs attention today
python3 briefing.py

# Safe test run: no real invoices, no Telegram messages
bash mrs_higgins.sh --dry-run

# Live run
bash mrs_higgins.sh

# Only one platform
bash mrs_higgins.sh --platform Fiverr
```

## Scripts

| Script | What it does |
|---|---|
| `briefing.py` | Morning summary in the terminal: income, scout leads, routing log, generated copy, recent logs. Run this first. |
| `front_desk_lady.py` | Loads packages from `saas_packages/`, routes each one to its target platforms, and creates a Voltage Lightning invoice for each route. Writes `front_desk_routing_log.json`. Options: `--dry-run`, `--platform NAME`, `--packages-dir DIR`. |
| `bookkeeper.py` | Checks each routed payment hash against the LNbits API and writes `income_summary.json` with settled, pending, and untracked items. |
| `the_closer.py` | Reads pending payments and sends follow-up messages through Telegram. Keeps a dedup log in `closer_sent.json`. |
| `copywriter.py` | Calls Ollama to write platform-specific listings into `copy_output/`. Options: `--dry-run`, `--platform NAME`, `--model NAME`, `--packages-dir DIR`. |
| `scout.py` | Watches Fiverr and Upwork pages with headless Chromium for leads that match your packages. Writes `scout_leads.json`. Options: `--watch` (poll continuously), `--no-headless`, `--packages-dir DIR`. |
| `the_ledger.py` | Scores every package and platform pair: settled payment +10, pending payment +4, each scout lead hit +3, copy generated +2. Writes `the_ledger.json` and `the_ledger_report.txt`. |
| `front_desk_ui.py` | Small local web dashboard (Flask) for the ledger, income, routing log, and a "Ship it" button. Uses `templates/` and `static/`. |
| `mrs_higgins_cli.py` | Terminal menu for the briefing, the ledger, and the pipeline. |
| `mrs_higgins.sh` | Runs the pipeline in order: front desk, bookkeeper, closer, copywriter, scout. Writes `logs/run_<timestamp>.log`. Options: `--dry-run`, `--platform NAME`. |
| `setup.sh` | First-time setup: folders, config template, Python check, LNbits, Ollama. Uses the folder where the script sits. |

## Run order

```
briefing.py         what needs attention
front_desk_lady.py  route packages, create invoices
bookkeeper.py       reconcile payments
the_closer.py       follow up on pending invoices
copywriter.py       write listings
scout.py            find leads
the_ledger.py       score the results
```

`mrs_higgins.sh` runs the middle five steps. Run `briefing.py` and `the_ledger.py` yourself, or use `mrs_higgins_cli.py`.

## Environment variables

Environment variables override the matching config value where the code reads them.

| Variable | Used by | Purpose |
|---|---|---|
| `LIGHTNING_ACCOUNT_ID` | `front_desk_lady.py` | Lightning address shown on routed listings |
| `VOLTAGE_API_KEY` | `front_desk_lady.py` | Key for Voltage invoice creation |
| `LNBITS_URL` | `bookkeeper.py` | LNbits base URL, for example `http://localhost:5000` |
| `LNBITS_INVOICE_KEY` | `bookkeeper.py` | LNbits invoice/read key |
| `TELEGRAM_BOT_TOKEN` | `the_closer.py` | Bot token for follow-up messages |
| `TELEGRAM_CHAT_ID` | `the_closer.py` | Chat ID that receives follow-ups |
| `OLLAMA_URL` | `copywriter.py` | Ollama URL, default `http://localhost:11434` |
| `OLLAMA_MODEL` | `copywriter.py` | Model name, default `qwen2.5:1.5b` |
| `SCOUT_INTERVAL` | `scout.py` | Seconds between polls in `--watch` mode, default `300` |

## Package format

Each file in `saas_packages/` is a JSON product description:

```json
{
  "name": "Local AI Chatbot Setup",
  "tagline": "Your own private AI. No subscriptions.",
  "description": "What you deliver, in a few sentences.",
  "features": ["Feature one", "Feature two"],
  "target_platforms": ["Fiverr", "Upwork", "Nostr"],
  "pricing_model": "Flat fee $149",
  "price_sats": 150000,
  "estimated_roi_per_business": "Replaces a $20-100 monthly chat subscription",
  "delivery_days": 3
}
```

Three example packages are included: `android_dev_environment.json`, `lightning_payment_integration.json`, and `local_ai_chatbot_setup.json`.

## Files it writes

These are local state files, not tracked by Git.

| File | Written by | Contents |
|---|---|---|
| `front_desk_routing_log.json` | `front_desk_lady.py` | Each routed package, platform, status, invoice |
| `income_summary.json` | `bookkeeper.py` | Settled, pending, and untracked payments |
| `closer_sent.json` | `the_closer.py` | Dedup log of follow-up messages |
| `copy_output/` | `copywriter.py` | Listings per package and platform |
| `scout_leads.json` | `scout.py` | Leads found by the scanner |
| `the_ledger.json`, `the_ledger_report.txt` | `the_ledger.py` | Scores and a readable report |
| `logs/` | `mrs_higgins.sh` | Timestamped run logs |

## Notes

- Start with `--dry-run`. It skips invoice creation and messages.
- `sed -i` can fail on SD card paths on Android. Copy a file to your home folder, edit it there, then copy it back.
- Ollama can crash when memory is tight. `qwen2.5:1.5b` is a stable small default.
- `scout.py` needs Selenium and Chromium. It is heavy on a phone, so run it when you need it.

## License

MIT. See `LICENSE`.
