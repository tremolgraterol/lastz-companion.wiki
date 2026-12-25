<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/banner.jpeg" width="860" alt="lastz-companion">
</p>

# lastz-companion — Wiki

Your copilot for **Last Z: Survival Shooter**: routine bot, desktop dashboard with SQLite alliance reports, and a local LLM chatbot. All driven by live Lua injection — no clicks, no macros, no OCR.

<sub>Fan project, not affiliated — no game assets used.</sub>

🌐 **English** · [Español](Home) · [Português](Home.pt) · [Tiếng Việt](Home.vi) · [Türkçe](Home.tr) · [Indonesia](Home.id) · [Deutsch](Home.de) · [Français](Home.fr) · [Русский](Home.ru) · [한국어](Home.ko) · [日本語](Home.ja) · [简体中文](Home.zh-CN)

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/info.jpeg" width="760" alt="lastz-companion">
</p>

## Quick Start

1. Download [`lastz-companion-setup.exe`](https://github.com/tremolgraterol/lastz-companion/releases/latest) (or portable `lastz-companion.zip`) — **no Python required**. Official Release binaries are Authenticode-signed & malware-scanned via **SignPath**.
2. Install and launch **lastz-companion** while **Last Z** (`Survival.exe`) is open.
3. Switch UI language in 1 click via **`🌐 EN / ES / Auto`** (optional **`📌`** pin on the header), or open **Settings** at the bottom (`donate_gold_cap` defaults to **`0`** diamonds/day for F2P safety).

Or from source: double-click `install.bat` and run `python -u bot/lastz_agent.py watch`.

## Features

| Feature | Description |
|---------|-------------|
| **`daily`** | Full daily routine: tech donations, ally help, mail (18 groups), quests, activity, gifts, VIP, battle pass, PVE, resources & fuel, radar |
| **`watch`** | 24/7 daemon: help, finished radars, mail, gifts, hospital batch heal, closes reward popups, official news & gift codes, incoming attack alerts |
| **`dashboard`** | Desktop panel (`lastz-companion.exe`, normal window with optional `📌` pin): **Status** (compact alliance KPI cards with `#rank / N`, live Today's VS Duel + Top 5, clickable Alliance Health tiles), **Activity** (sortable/searchable live hours + Player Card), **Reports** (unified general tracking with always-visible **`Alliance`** column, clickable KPI bar incl. **`Former`** members with live alliance tracking, **interactive Player Detail Card** & 1-click Copy, **ISO week selector** & **Export CSV** from `lastz.db`), **Tech** (private research advisor reading your real 21 branches — never sent to chat), Logs & quick language switcher |
| **`chatbot`** | Monitors alliance + R4/R5 chats with local LLM (`LM Studio` + `game_knowledge.md` incl. [StressWar Planner](https://lastz.stresswar.com)), multilingual question detection, daily VS briefings, and R4/R5 on-demand chat reports (`!report`, `!top`, `!vs`, `!nooutput`, `!loss`, `!inactive`, `!player`, `!cmds`) |
| **`do`** | Natural language → Lua execution using the verified API (`bot/game_api.md`) |

## Deep-dive pages (Spanish)

- [[Instalación]] · [[Comandos]] · [[FAQ]]
- [[Cómo funciona]] · [[API interna]] · [[El comando do]] · [[Chatbot]]
- [[Hospital]] · [[Observador de presencia]] · [[Ranking y baremo]] · [[Roadmap]]
- [README (English)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.md) · [Docs Site (12 languages)](https://tremolgraterol.github.io/lastz-companion/)

## Author

Open-source community project (**MIT**).

> ⚠️ Automating an online game may violate its Terms of Service. Use at your own risk.
