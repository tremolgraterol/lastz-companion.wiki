<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/banner.jpeg" width="860" alt="lastz-companion">
</p>

# lastz-companion — Wiki (Deutsch)

Dein Copilot für **Last Z: Survival Shooter**: Routine-Bot,
Allianz-Werkzeuge und lokaler LLM-Chatbot — per Live-Lua-Injektion im
Spielprozess. Keine Klicks, keine Makros, kein OCR.

<sub>Fan-Projekt, unabhängig — keine Spiel-Assets.</sub>

🌐 [[Home.en|English]] · [[Home|Español]] · [[Home.pt|Português]] ·
[[Home.vi|Tiếng Việt]] · [[Home.tr|Türkçe]] · [[Home.id|Indonesia]] ·
**Deutsch** · [[Home.fr|Français]] · [[Home.ru|Русский]] ·
[[Home.ko|한국어]] · [[Home.ja|]] · [[Home.zh-CN|]]

## Schnellinstallation (1 Klick)

**Voraussetzung**: Windows 10/11 + geöffneter Spielclient (Survival.exe).

1. ZIP laden: grüner **Code → Download ZIP** im Repo, entpacken
2. **Doppelklick** auf `install.bat` — installiert Python selbst falls
   fehlend (`winget`), richtet Abhängigkeiten ein, fragt nach Autostart
3. Bei geöffnetem Spiel:

```bash
cd bot
python -u lastz_agent.py daily    # komplette Routine
python -u lastz_agent.py watch    # autonomer Daemon
```

## Funktionen

| Befehl | Beschreibung |
|--------|--------------|
| `daily` | Komplette Routine: Tech-Spenden, Allianzhilfe, Post, Quests, VIP, Pass, Radar, Ressourcen + Treibstoff |
| `watch` | Autonom während das Spiel offen: hilft Mitgliedern, sammelt Belohnungen, heilt Krankenhaus, schließt Popups |
| Chatbot | Beantwortet Spielfragen im Allianz-Chat |
| News | Postet Ankündigungen + Gift-Codes ~alle 8 Min |
| VS-Briefing | Tägliche VS-Duel-Erinnerung |
| `say`/`chat` | Chat lesen und Nachrichten senden |

## Detailseiten

Vertiefte Doku auf Spanisch / Englisch:

- [[Instalación]] · [[Comandos]] · [[FAQ]]
- [[Cómo funciona]] · [[API interna]] · [[El comando do]] · [[Chatbot]]
- [[Hospital]] · [[Observador de presencia]] · [[Ranking y baremo]] · [[Roadmap]]
- [README (Deutsch)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.de.md)

## Autor

**[0mG]Tr3w0L** — R4 der Allianz **OMEGA**, Zone #789.

> ⚠️ Ein Online-Spiel zu automatisieren kann gegen die
> Nutzungsbedingungen verstoßen — Nutzung auf eigene Gefahr.
