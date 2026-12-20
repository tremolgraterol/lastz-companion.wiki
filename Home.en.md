<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/banner.jpeg" width="860" alt="lastz-companion">
</p>

# lastz-companion — Wiki (English)

Your copilot for **Last Z: Survival Shooter**: routine bot, alliance tools
and a local-LLM chatbot — driven by live Lua injection inside the game
process. No clicks, no macros, no OCR.

<sub>Fan project, not affiliated — no game assets used.</sub>

🌐 **English** · [[Home|Español]] · [[Home.pt|Português]] ·
[[Home.vi|Tiếng Việt]] · [[Home.tr|Türkçe]] · [[Home.id|Indonesia]] ·
[[Home.de|Deutsch]] · [[Home.fr|Français]] · [[Home.ru|Русский]] ·
[[Home.ko|한국어]] · [[Home.ja|]] · [[Home.zh-CN|]]

## Quick install (1 click)

**Requires**: Windows 10/11 + the game client (Survival.exe) open.

1. Download ZIP: green **Code → Download ZIP** button on the repo page, extract it
2. **Double-click** `install.bat` — auto-installs Python if missing
   (`winget`, zero interaction), installs deps, offers Windows autostart
3. With the game open:

```bash
cd bot
python -u lastz_agent.py daily    # full routine
python -u lastz_agent.py watch    # autonomous daemon
```

## What it does

| Feature | Description |
|---------|-------------|
| `daily` | Full routine: tech donations, alliance help, mail, quests, VIP, battle pass, radar, resource + fuel collection |
| `watch` | Autonomous daemon while the game is open: helps members, claims rewards, heals hospital, closes popups |
| Chatbot | Answers game questions in alliance chat |
| News | Posts official news + gift codes to the alliance board ~every 8 min |
| VS briefing | Daily VS Duel reminder on the board |
| `say`/`chat` | Read and send alliance chat messages |

## Detailed pages

Deep docs are maintained in Spanish / English:

- [[Instalación]] · [[Comandos]] · [[FAQ]]
- [[Cómo funciona]] · [[API interna]] · [[El comando do]] · [[Chatbot]]
- [[Hospital]] · [[Observador de presencia]] · [[Ranking y baremo]] · [[Roadmap]]
- [README (English)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.md)

## Author

**[0mG]Tr3w0L** — R4 of **OMEGA**, battle zone #789.

> ⚠️ Automating an online game may violate its Terms of Service —
> use at your own risk.
