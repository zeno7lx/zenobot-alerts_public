# zenobot_alerts

A 24/7 alert bot for Solana tokens and Meteora DLMM positions. It runs on **your own small server**, sends alerts to **your own Telegram bot**, and has a password-protected **web dashboard**. Telegram and the dashboard share the same settings, so a change in one shows up in the other within a few seconds.

| Module | What it does |
|---|---|
| 📡 **A: Global Volume Scanner** | Every 10 seconds it checks Jupiter's top-trending and top-traded token lists for your timeframe (5m / 1h / 24h). It alerts when a token's volume, market cap range and **total fees** (in SOL) match your filters. There's a cooldown per token and a blacklist. **⭐ Set as default** saves your settings, and **↩ Restore default** brings them back after experimenting. |
| 🎯 **B: Token Alerts** | Watches specific tokens for a Volume, Price (USD or SOL) or Market-cap threshold. Sends **"Special Alert Hit!"** when it's reached, with **❌ Cancel this alert** and **🎯 Token Alerts** buttons under the message. |
| 🚪 **C: Exit Alerts** | Watches **RSI** and/or **Bollinger Bands** on the live, still-open candle every 10 seconds (1m / 5m / 15m / 1h / 4h). It alerts instantly, then reminds you every 5 minutes while the condition holds. Each alert runs for the time you choose, and you get an **⏰ ending soon** warning 1 hour before it ends (with an Extend 24h button). Every alert message has **❌ Cancel this alert** and **🚪 Exit Alerts** buttons. |

Every time something is switched **ON or OFF**, from Telegram or the dashboard, the bot sends a Telegram message confirming it.

**What it costs:**
- **Server:** about **€5–8/month** for a small cloud server. The guide uses Hetzner; any Ubuntu server works.
- **Data:** the data sources are free.
- **Coding:** none needed.

---

## 🚀 Install from zero (about 30 minutes, no coding)

You'll need:
- a Telegram account
- a computer with a web browser
- a way to pay for a small server: card or PayPal

### Step 1: Create your Telegram bot
1. In Telegram, open **@BotFather** and send `/newbot`.
2. **Name:** anything you like, e.g. `My Alerts`.
3. **Username:** must end in `bot`, e.g. `myname_alerts_bot`. If it's taken, try another.
4. BotFather replies with a **token** like `7123456789:AAH...`. Copy it somewhere safe and **never share it**; anyone with it controls your bot.
5. Open your new bot and press **Start**. A bot can't message you until you've done this.

### Step 2: Get your Chat ID
1. In Telegram, open **@userinfobot** and press **Start**.
2. It replies with your **Id**, a number like `123456789`. Copy it.

The bot only obeys this ID. Anyone else who finds your bot gets "⛔ This bot is private".

### Step 3: Get your free Jupiter API key (recommended)
1. Go to **developers.jup.ag/portal**, sign up, and generate an API key on the free plan.
2. Copy the key.

Without a key the bot still works, but Jupiter allows only half as many requests per minute.

### Step 4 (optional): GMGN API key
The bot gets each token's total fees from Metlex. A GMGN key is only a **backup**, used when Metlex doesn't answer. You can skip it now and add it later.
1. Create a **read-only** key (trading disabled) at **gmgn.ai/ai**.
2. If the key has an **IP whitelist**, add your server's IP address once you have the server (Step 5).

### Step 5: Rent a server (Hetzner example)
1. Sign up at **hetzner.com/cloud** and verify your account. Hetzner may ask for a small prepayment through PayPal, or ID verification.
2. In the **Cloud Console**, create a project, then click **Add Server**:

| Setting | Choose |
|---|---|
| Location | any in Europe, e.g. **Nuremberg** or **Falkenstein** |
| Image | **Ubuntu 24.04**, the plain OS image (*not* a Docker app image) |
| Type | **CX23** (2 vCPU, 4 GB RAM) or similar. The smallest shared plan is enough |
| Networking | **Public IPv4** ON |
| SSH keys | leave empty. You'll receive a root password by email |
| Volumes, Firewalls, Backups, Placement groups, Labels, Cloud config | leave all off |
| Name | e.g. `alerts` |

3. Click **Create & Buy now**. Within a minute you get an email with the server's **IP address** (like `203.0.113.7`) and **root password**.

Any other provider (OVHcloud, IONOS, Contabo, Hostinger, DigitalOcean…) works too. Choose Ubuntu 22.04, 24.04 or 26.04 with at least 1 GB of RAM.

### Step 6: Connect to the server
- **Mac:** open **Terminal** (Cmd+Space, type "Terminal").
- **Windows:** open **PowerShell**.

Type the following, using your server's IP without anything after it:
```
ssh root@YOUR.SERVER.IP
```
- Answer `yes` to the first question.
- Paste the password from the email with Cmd+V (Mac) or right-click (Windows), then press Enter. Nothing appears while you paste a password; that's normal.
- The first time, the server may ask you to change the password: type the old one once, then a new one twice.

You're connected when the line starts with `root@…`.

### Step 7: Run the installer
Look at your browser's address bar on this GitHub page. It reads `github.com/OWNER/REPO`. Put those two parts into this command and paste it into the terminal:
```
curl -fsSL https://raw.githubusercontent.com/OWNER/REPO/main/install.sh | sudo bash
```
For example, if the page is `github.com/alice/zenobot-alerts`, the command contains `alice/zenobot-alerts`.

The installer asks for:
1. **the repository address**: the same page address, e.g. `https://github.com/alice/zenobot-alerts`
2. a **GitHub token**: just press Enter (it's only needed for private repositories)
3. your **Telegram token** from Step 1 (hidden while you type or paste)
4. your **Chat ID** from Step 2
5. a **dashboard password**: type one, or press Enter to get one generated
6. your **GMGN key** (Step 4): press Enter to skip
7. your **Jupiter key** (Step 3)
8. the **dashboard address**: press Enter to accept the suggestion. It looks like `https://203-0-113-7.sslip.io`, a free address made from your server's IP with a real HTTPS certificate.

The first build takes about 5 minutes. When it's done you receive **"✅ zenobot_alerts is online"** in Telegram.

### Step 8: Open the dashboard
1. Open the address the installer printed.
2. Log in with username **`admin`** and your dashboard password.
3. Forgot the password? Run `zenobot password` on the server. Send `/dashboard` to your bot to get the link again.

### Step 9: Check everything
On the server, run:
```
zenobot test
```
Every line should say **OK**:
- **GMGN:** shows "skipped" if you didn't add a key. That's fine.
- **Jupiter chart candles:** if this one FAILS, exit alerts automatically use GeckoTerminal candles instead.

**Done.** The bot runs 24/7 and restarts by itself after crashes or server reboots. You can close the terminal by typing `exit`.

**Last step:** the Volume Scanner starts **OFF**, so it doesn't alert before you've set your filters. In Telegram, send `/settings` → **📡 Global Volume Scanner** → **Configure**, set your values, then switch it ON. Token Alerts and Exit Alerts are ready as soon as you add an alert.

---

## 🔑 Your keys and privacy

- **Where keys live:** your Telegram token, Chat ID, dashboard password and API keys are stored **only on your server**, in `/opt/zenobot_alerts/.env`, readable only by root. They're never uploaded anywhere.
- **Changing them later:** run `zenobot edit`. Save with **Ctrl+O**, then **Enter**, then exit with **Ctrl+X**. The bot restarts with the new values by itself.
- **If you make your own copy on GitHub:** never upload a `.env` file to it.
- **Your alerts and settings** are in a small database on your server, in a Docker volume called `zenobot_data`. Updates never touch it.

---

## 📱 Using it

**Telegram:** send `/settings` (or `/start`).
- Tap a module to see its status. **Configure** opens its settings.
- **Typed values:** some buttons ask you to type a value. You can use shortcuts like `50k`, `1.5m`, `12h`, `3d`. Send `/cancel` to stop.
- **New alerts:** tap ➕ and send the token's contract address (CA). Adjust the settings on the card, then tap **▶️ Activate**.
- **Data sources:** `/status` shows whether each one is responding.

**Web dashboard:** the same settings arranged in tabs. It refreshes every 3 seconds, and the pills at the top show data-source health.

### How alerts behave
- **Scanner:** a token alerts at most once per *cooldown*. Blacklisted tokens, SOL, USDC and USDT are ignored. At most 8 alerts are sent per scan, so a market-wide pump can't flood you.
- **Token alerts fire once per crossing.** After firing, an alert re-arms once the condition is no longer true.
- **Exit alerts are real-time.**
  - They're checked every 10 seconds on the live candle.
  - While the condition stays true, you get a reminder every 5 minutes.
  - A brand-new token needs at least as many candles as the indicator length, e.g. 15 candles for RSI 14.
- **RSI + BB together:**
  - **"ALL must hit"** needs both indicators.
  - **"ANY can hit"** needs only one.
  - If both are OFF, the alert won't switch on and you get a warning.
- **Bollinger:** fill **either** "Min above Middle Band %" **or** "Min above Upper Band %". `0` means touching or above the band; `2` means at least 2% above it.
- **Durations:** each exit alert switches off after its duration. You get a warning 1 hour before. Changing the duration of a running alert restarts the countdown from now.

### Server commands

| Command | What it does |
|---|---|
| `zenobot status` | check it's running |
| `zenobot logs` | live logs (Ctrl+C to exit) |
| `zenobot restart` | restart the bot |
| `zenobot edit` | change token, chat ID, password or API keys |
| `zenobot password` | show the dashboard password |
| `zenobot test` | check every data source |
| `zenobot scan` | run one scanner pass without sending alerts, and explain why tokens pass or are skipped |
| `zenobot ip` | show the server's IP (for a GMGN whitelist) |
| `zenobot update` | download the latest version from GitHub and restart (your alerts and settings are kept) |

---

## 🔌 Data sources (all free)

| Need | Source | Notes |
|---|---|---|
| Finding tokens; volume, market cap, % change | **Jupiter** Tokens API: top trending + top traded, 100 tokens each, every 10 s | Top trending is read through Metlex's relay first, top traded directly from Jupiter. Each falls back to the other route. |
| **Total fees** (SOL) | **Metlex** (`total_fee`), with **GMGN** as backup | Checked for tokens that passed the other filters. Cached for 3 minutes. |
| Live price | **Jupiter** Price API | One request every 10 s for all exit alerts. Falls back to GeckoTerminal. |
| Candles for RSI/BB | **Jupiter** chart data (USD, all pools combined, same as the jup.ag chart), then **GeckoTerminal**, then **Meteora** | Refreshed every 2 minutes. The live candle is updated from Jupiter prices every 10 s. |

- **Unofficial endpoints:** the Jupiter chart data and the Metlex relay are what those websites use for themselves, not official public APIs, so they can change without notice. If one stops working, the bot switches to the backup source automatically, and the health pills show it.
- **Rate limits:** every source has its own rate limiter, and the bot pauses a source by itself if it answers "too many requests" (HTTP 429).
- **Scanner coverage:** the "top traded" list holds the 100 tokens with the most volume. If the 100th has less volume than your threshold, every token above your threshold was checked. `zenobot scan` shows this.

---

## 🛠 Troubleshooting

| Problem | Fix |
|---|---|
| `curl: (6) Could not resolve host` | Check the OWNER/REPO part of the command, and that the repository is public. |
| `ssh: Could not resolve hostname` | Type only the IP, e.g. `ssh root@203.0.113.7`, with nothing like `/32` after it. |
| Can't type the password in Hetzner's browser console | Use Terminal (Mac) or PowerShell (Windows) instead (Step 6). |
| No "online" message on Telegram | Make sure you pressed **Start** in your bot. Check `zenobot logs`. Fix the token or Chat ID with `zenobot edit`. |
| Bot replies "⛔ This bot is private" | `CHAT_ID` doesn't match your Telegram ID. Ask @userinfobot again and fix it with `zenobot edit`. |
| Dashboard doesn't open | Wait 2 minutes after installing; the certificate takes a moment. Use the exact `https://…sslip.io` address. Check `zenobot status`. |
| Dashboard keeps asking for the password | The username is `admin`. Run `zenobot password`. |
| `zenobot update` asks for a GitHub username | The repository is no longer public or was renamed. Ask the owner, or use your own fork (below). |
| `zenobot update` says "not possible to fast-forward" | Run `cd /opt/zenobot_alerts && git fetch && git reset --hard origin/main`, then `zenobot update`. Your settings are kept. |
| `zenobot test` says `AUTH_IP_BLOCKED` | Add the server IP (`zenobot ip`) to your GMGN key's whitelist on gmgn.ai. |
| Exit alert shows ⚠️ "only N candles of history" | The token is too new for your RSI/BB lengths. Use a smaller timeframe or shorter lengths, or wait. |

---

## 🍴 Want your own copy to customize? (optional)

1. Click **Fork** at the top of this GitHub page, then **Create fork**. You now have your own copy at `github.com/YOUR-NAME/REPO`.
2. Use **your fork's address** in Step 7.

From then on, `zenobot update` installs whatever is in your fork.

**Changing a file:**
1. Open it on GitHub, click the **pencil icon**, edit, then **Commit changes**.
2. Run `zenobot update` on the server.

**Easy tweaks:**
- **Scan frequency / max alerts per scan:** the top of `app/modules/scanner.py` (`INTERVAL_S`, `MAX_ALERTS_PER_SCAN`).
- **Exit-alert speed and reminder interval:** the top of `app/modules/exit_alerts.py` (`INTERVAL_S`, `REMINDER_MINUTES`).
- **Default scanner values:** `DEFAULT_SCANNER` in `app/db.py`.
- **Alert message wording:** `app/formatting.py`.

**Private fork:**
1. Create a read-only GitHub token: Settings → Developer settings → Fine-grained tokens → only that repository, "Contents: Read".
2. Paste the token when the installer asks for it.

---

## ☁️ Other hosting

- **Any Ubuntu VPS:** same steps as above. On 1 GB servers the installer adds swap automatically.
- **Railway** (needs a credit/debit card):
  1. New Project → Deploy from GitHub repo.
  2. Add the variables `TELEGRAM_BOT_TOKEN`, `CHAT_ID`, `DASHBOARD_PASSWORD`, `JUPITER_API_KEY` and `PORT=8080`.
  3. Attach a Volume at `/data`.
  4. Generate a domain on port 8080.
- **Fly.io:**
  1. Launch an App from the repository; `fly.toml` sets things up.
  2. Add the same values as Secrets, then Deploy.

---

## 🗂 Project structure

```
├── main.py                  starts the Telegram bot, web dashboard and the 3 alert loops
├── install.sh               one-command installer for any Ubuntu server
├── scripts/zenobot          the "zenobot" server command (update, logs, test…)
├── docker-compose.yml       bot + Caddy (automatic HTTPS)
├── Caddyfile, Dockerfile    web server and app build
├── .env.example             list of settings (the real values live only on your server)
├── app/
│   ├── config.py            reads the settings
│   ├── db.py                SQLite database + default settings
│   ├── services.py          validation shared by Telegram and the dashboard
│   ├── datasources.py       Jupiter / GeckoTerminal / Meteora / Metlex / GMGN clients, caching, fallbacks
│   ├── ratelimit.py         rate limiter
│   ├── indicators.py        RSI + Bollinger Bands
│   ├── formatting.py        alert message templates
│   ├── notifier.py          sends Telegram messages
│   ├── telegram_ui.py       Telegram menus and buttons
│   ├── diag.py              "zenobot test" and "zenobot scan"
│   ├── modules/             scanner.py (A), token_alerts.py (B), exit_alerts.py (C)
│   └── web/                 dashboard API + page
└── tests/test_offline.py    automatic tests with fake market data
```

*Not financial advice. Alerts depend on third-party data that can be delayed, incomplete or wrong. Always double-check before acting. You use this software at your own risk.*
