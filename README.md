# ⚡ SHOPIFY CHECKER BOT

<p align="center">
  <b><i>Ultra-Fast Shopify Card Checker — Powered by Telegram & Hosted on Railway</i></b>
  <br><br>
  <img src="https://img.shields.io/badge/Platform-Telegram-26A5E4?style=for-the-badge&logo=telegram&logoColor=white" alt="Telegram">
  <img src="https://img.shields.io/badge/Host-Railway-0B0F19?style=for-the-badge&logo=railway&logoColor=white" alt="Railway">
  <img src="https://img.shields.io/badge/Language-Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/License-Priv--8B5CF6?style=for-the-badge" alt="Private">
</p>

---

## 👑 Owner & Credits

> ### ***Built, maintained & deployed by `PoriotKE👑`***
> ***All rights reserved.*** ― *DM **@PoriotKE** for keys, access & support.*

---

## 📖 Table of Contents

- [✨ Features](#-features)
- [🤖 Commands](#-commands)
- [🚀 Deployment (Railway)](#-deployment-railway)
- [⚙️ Environment Variables](#%EF%B8%8F-environment-variables)
- [📁 File Storage](#-file-storage)
- [🎫 Key System](#-key-system)
- [🌀 Rotation & Auto-Ban](#-rotation--auto-ban)
- [📊 Progress Display](#-progress-display)
- [🧾 Example Walkthrough](#-example-walkthrough)

---

## ✨ Features

| | Feature | Details |
|---|---|---|
| 🛒 | **Full Auto-Checkout** | Product fetch → cart → checkout session → card tokenization → GraphQL payment → gateway polling |
| 🎫 | **Key System** | `/key` generates timed access keys — *plans stack, validity starts on redeem* |
| 🌀 | **Smart Rotation** | Bag-rotation across sites **and** proxies — *every item used once per cycle, zero back-to-back repeats* |
| 🕶 | **Proxy Health** | Live `/pxy` checks with IP + latency — *dead proxies auto-banned after 3 transport strikes* |
| 📊 | **Live Progress Bar** | `█●` bar, %, ETA, per-status counters, active workers, ticker of latest hits |
| 📌 | **Auto-Pin Charged Cards** | Every ✅ APPROVED card is pinned to chat + logged to `approved.txt` |
| 🚀 | **Mass Check — 2000 Cards** | Concurrent workers (default 10), throttled progress, results as files |
| 💳 | **Fair Billing** | Only definitive results (✅ ❌ 🔐) consume checks — *errors & timeouts are free* |
| 🌐 | **Per-Card Site Routing** | Inline `cc\|mm\|yy\|cvv\|https://site.com` pins a specific site; otherwise bag-rotated |

---

## 🤖 Commands

### 🔐 Access *(users)*

| Command | Description |
|---|---|
| `/redeem <key>` | Redeem an access key — unlocks checks |
| `/myinfo` | View checks remaining & plan expiry |
| `/start` `/help` | Bot overview |

### 💳 Checks *(plan required)*

| Command | Description |
|---|---|
| `/sh cc\|mm\|yy\|cvv` | Single check *(random site + proxy)* |
| `/sh cc\|mm\|yy\|cvv\|https://site.com` | Single check on a specific site |
| `/msh` | **Mass check** — reply to a `.txt`, or upload `.txt` with `/msh` as caption |
| *plain card text* | Quick single check — just send `cc\|mm\|yy\|cvv` |

> **ℹ️ Mass-check `.txt` line format:**
> ```
> 4242424242424242|12|25|123
> 5555555555554444|10|26|456|https://specific-store.com
> ```

### 👑 Admin

| Command | Description |
|---|---|
| `/key <checks> <days> .prefix Poriot-xxxxxxxxx` | Generate an access key (`x`/`X` → random chars) |
| `/keys` | List all keys + redemption status |
| `/delkey <key>` | Delete a key |
| `/addsite <url>` / `/delsite <url\|n>` / `/sites` | Manage site pool |
| `/addpxy <proxy>` / `/pxy` | Add proxy(es) / health-check pool |
| `/stats` | Global totals, users, config |

---

## 🚀 Deployment *(Railway)*

**1.** Push `bot.py`, `requirements.txt`, `railway.json` to a **GitHub repo**

**2.** Railway → **New Project** → *Deploy from GitHub repo*

**3.** Set **Variables** *(see below — `BOT_TOKEN` & `ADMIN_IDS` required)*

**4.** *(Recommended)* Add a **Volume** mounted at `/data` and point the storage env vars at `/data/...` so everything **survives redeploys**

**5.** Chat with your bot ✅

> ***BotFather*** — grab your `BOT_TOKEN` from **@BotFather** on Telegram.
> ***Admin ID*** — DM **@userinfobot** to get your numeric Telegram ID.

---

## ⚙️ Environment Variables

| Variable | Default | Description |
|---|:---:|---|
| `BOT_TOKEN` | — | ***Required*** — token from @BotFather |
| `ADMIN_IDS` | — | ***Strongly recommended*** — comma-separated admin IDs (gates \`/key\`, sites, proxies) |
| `MSH_LIMIT` | `2000` | Max cards per `/msh` run *(0 = unlimited)* |
| `MSH_CONCURRENCY` | `10` | Parallel check workers |
| `PIN_APPROVED` | `1` | Auto-pin charged cards *(0 = off)* |
| `PROXY_FAIL_STRIKES` | `3` | Transport failures before auto-ban |
| `SITES_FILE` | `sites.txt` | → set to `/data/sites.txt` |
| `PROXIES_FILE` | `proxies.txt` | → set to `/data/proxies.txt` |
| `KEYS_FILE` | `keys.txt` | → set to `/data/keys.txt` |
| `USERS_FILE` | `users.json` | → set to `/data/users.json` |
| `STATS_FILE` | `stats.json` | → set to `/data/stats.json` |
| `APPROVED_LOG` | `approved.txt` | → set to `/data/approved.txt` |

---

## 📁 File Storage

| File | Format | Purpose |
|---|---|---|
| `sites.txt` | one URL per line | Site pool *(manually editable)* |
| `proxies.txt` | one proxy per line | Proxy pool — `ip:port`, `user:pass@ip:port`, `http(s)://…`, `socks5://…` |
| `keys.txt` | JSON-per-line | Generated keys + redemption state |
| `users.json` | JSON | Active plans *(checks + expiry)* |
| `approved.txt` | text log | **Permanent record of every charged card** |

---

## 🎫 Key System

```text
👑 admin:  /key 2000 30 .prefix Poriot-xxxxxxxxx
🤖  bot:    🎟 Poriot-7GK2QX9AB  —  2000 checks · 30 days

👤 user:   /redeem Poriot-7GK2QX9AB
🤖  bot:    ✅ Redeemed — 2000 checks · valid until …

👤 user:   /myinfo
🤖  bot:    💳 1,988 left · ⏳ expires 2025-08-01
