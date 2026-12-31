# Bitaxe Power Analysis 📊

![Licence: MIT](https://img.shields.io/badge/licence-MIT-blue)
![Language: Bash](https://img.shields.io/badge/language-Bash-green)

A Bash script that checks up to four Bitaxe or NerdQAxe++ miners and sends a report card for each one to Telegram: power, hashrate, efficiency, temperatures, shares and pool. It also keeps logs in text, CSV and JSONL.

**Current version: `power_analysisv2.sh`.** Tested on a Raspberry Pi 5 (8 GB) running Umbrel with Bitcoin Core 32.1, a Bitaxe Gamma and a NerdQAxe++.

Crafted by [@chiefb_sol on X](https://x.com/chiefb_sol), vibe coding with Claude.

**Disclaimer:** use this script at your own risk. Read it and test it before you rely on it.

## Contents

- [Example report](#example-report)
- [Supported miners](#supported-miners)
- [What you need](#what-you-need)
- [Setup](#setup)
- [Settings](#settings)
- [After an umbrelOS update](#after-an-umbrelos-update)
- [Log files](#log-files)
- [Troubleshooting](#troubleshooting)
- [Version history](#version-history)

## Example report

```
📊 30mins Report Card 📊

⛏️ Miner:           bitaxegamma
🌐 IP Address:      192.168.1.106
🕒 Uptime:          12h 34m 56s
🔋 Board Power:      24.80W
⚙️ Frequency:        762.5 MHz
🔧 Core Voltage:      1220 mV
──────────────
🤖 Hashrate:          1.55 TH/s
💡 Efficiency:       16.00 J/TH
🌡️ Ambient Temp:     12.50°C
🔥 ASIC Temp:        52.00°C
🔌 Vol Reg Temp:     51.00°C
💨 Fan Speed:        62.00%
──────────────
⭐ BestDiff:        9.2G
🌟 DiffBoot:        4.2M
📈 Shares:          842
⏳ AvgShares/hr:     66.92
🏊 Pool:            public-pool.io
📊 Pool Difficulty: 16384
🎯 NetworkDiff:     126.7T
💰 Wallet: YOUR_BITCOIN_ADDRESS

🕒 Time: 08:30:00 UTC
📅 Date: Thu Dec 31 2026
```

| Line | Meaning |
|------|---------|
| Board Power | What the miner reports, not what it draws from the wall. A wall meter reads higher |
| Ambient Temp | Outdoor air temperature from the weather service Open-Meteo, not a sensor on the miner. Shows `N/A` if the service cannot be reached |
| BestDiff | The best share the miner has ever found |
| DiffBoot | The best share since the miner last restarted |
| AvgShares/hr | Shares divided by uptime. If the miner resets its share count without restarting, this reads low |
| Pool Difficulty | The size of share the pool is asking for |
| NetworkDiff | The current Bitcoin network difficulty, read from your own node. A share at or above this figure meets the difficulty for a block |
| Wallet | The user name set for the primary pool, so you can spot an unexpected change. Hide this line before you share a card in public |

## Supported miners

| Miner | Notes |
|------|---------|
| Bitaxe Gamma | Supported |
| NerdQAxe++ | Needs firmware v1.0.30 or later, because earlier versions do not report the pool difficulty correctly |

The script uses `poolDifficulty` if the miner reports it, and `stratumDiff` if not. If a miner is on its fallback pool, the card shows the fallback pool.

## What you need

- A Linux machine that is always on, such as a Raspberry Pi 5 running Umbrel
- A fixed IP address for each miner, set as a DHCP reservation on your router
- `jq`, `curl`, `bc` and `cron`
- A Telegram account
- For the NetworkDiff line only: a Bitcoin node in Docker, and access to `docker` without sudo

## Setup

**1. Install the tools**

```bash
sudo apt update && sudo apt install -y jq curl bc cron
sudo systemctl enable --now cron
```

**2. Create a Telegram bot**

1. In Telegram, message [@BotFather](https://t.me/BotFather), send `/newbot` and follow the prompts. Copy the bot token.
2. Send your new bot a message, such as `/start`.
3. Forward a message from the bot to `@GetIDsBot` to get your chat ID.
4. Test it with your own values:

```bash
curl -s -X POST "https://api.telegram.org/botYOUR_BOT_TOKEN/sendMessage" -d chat_id="YOUR_CHAT_ID" -d text="Test from my node"
```

**3. Download the script**

```bash
cd ~ && curl -fsSLO https://raw.githubusercontent.com/chiefbsol-cloud/bitaxe-power-analysis/main/power_analysisv2.sh && chmod 700 power_analysisv2.sh
mkdir -p ~/logs/power_analysis
```

**4. Add your settings**

```bash
nano ~/power_analysisv2.sh
```

Set your miners' IP addresses and your Telegram details near the top. The full list is under [Settings](#settings).

> 🔒 Never commit your real bot token or chat ID to a public repository.

**5. Test it**

```bash
bash ~/power_analysisv2.sh
```

You should get one card for each miner.

**6. Run it every 30 minutes**

Run `crontab -e` and add this line. Change the path if your script is somewhere else:

```
*/30 * * * * /bin/bash /home/umbrel/power_analysisv2.sh >> /home/umbrel/logs/power_analysis/cron.log 2>&1
```

## Settings

| Setting | What it is | Default |
|------|---------|---------|
| `UserMiners` | Number of miners, 1 to 4 | `2` |
| `MinerIPAddress1` to `4` | IP address of each miner, or `NULL` | Example addresses. Replace them |
| `TELEGRAM_CHAT_ID` | Your Telegram chat ID | Placeholder |
| `TELEGRAM_BOT_TOKEN` | Your Telegram bot token | Placeholder |
| `LATITUDE`, `LONGITUDE` | Your location for the outdoor temperature. These are further down, in the part that fetches the weather | Central London |
| `VREG_TEMP_LIMIT` | At or above this voltage regulator temperature (°C), a warning is written to `power_analysis.log`. It is not sent to Telegram | `65` |
| `BITCOIN_CONTAINER` | Docker container of your node | `bitcoin_app_1` |
| `BITCOIN_RPC_PORT` | RPC port of your node | `8332` |
| `ATTACH_*` | Attach a log file to the Telegram message, `YES` or `NO` | `NO` |
| `RECYCLE_*_HOURS` | Hours before a log is emptied. `0` turns this off | `336` (14 days) |

The two `BITCOIN_` defaults are for Bitcoin Core in Umbrel's Bitcoin Node app. For Bitcoin Knots on Umbrel use `bitcoin-knots_app_1` and `9332`. If the node does not answer within 10 seconds, NetworkDiff shows `N/A` and the card is still sent.

## After an umbrelOS update

> ⚠️ An umbrelOS update can remove your cron jobs, the tools you installed and your Docker access. A power cut has done the same. The script and logs in your home folder stay.

Run these again:

```bash
sudo apt update && sudo apt install -y jq curl bc cron
sudo systemctl enable --now cron
sudo usermod -aG docker umbrel
```

Log out and back in so the Docker access takes effect. Then add your cron line again with `crontab -e`.

## Log files

Each miner has its own folder in `~/logs/power_analysis/`, named after its IP address, such as `192_168_1_106`.

| File | Contents |
|------|---------|
| `power_analysis.log` | Readable text for each run |
| `power_metrics.csv` | All figures, for a spreadsheet |
| `power_metrics.jsonl` | The same figures for a database or dashboard, such as Grafana |
| `frequency_voltage_temps.csv` | Frequency, voltage and temperatures, for charts |
| `power_analysis_error.log` | Errors |

At one run every 30 minutes, expect about 1.2 MB for each miner over 14 days.

## Troubleshooting

| Problem | What to try |
|------|---------|
| No card | Read the error log: `cat ~/logs/power_analysis/192_168_1_106/power_analysis_error.log`, with your miner's address |
| A miner cannot be reached | `curl -s http://YOUR_MINER_IP/api/system/info \| jq .` should print its details |
| Nothing from Telegram | Run the test in step 2 again |
| NetworkDiff shows N/A | `docker ps` should work without sudo and list your node's container |

## Version history

| Version | Changes |
|------|---------|
| `power_analysisv2.sh` (28 Dec 2026) | Adds NetworkDiff. On 31 Dec 2026 that line moved from under DiffBoot to below Pool Difficulty. Also fixed that day: a missing temperature or efficiency shows `N/A` instead of `0.00`, the JSONL log stays valid when a figure is missing, and the script no longer ends with an error code after a good run |
| `power_analysisv1.sh` | Short form for difficulty (9.2G, 4.2M, 847K), frequency to one decimal place, wallet line. Dec 2026 fix: shows the right pool when a NerdQAxe++ is on its fallback |
| `power_analysis.sh` | First release |

## Related tools

- [block-analysis-tool](https://github.com/chiefbsol-cloud/block-analysis-tool): how quickly new blocks reach your node
- [peer-analysis-tool](https://github.com/chiefbsol-cloud/peer-analysis-tool): who your node is connected to

## Licence and contact

[MIT licence](LICENSE). For questions or ideas, open an issue or message [@chiefb_sol on X](https://x.com/chiefb_sol).
