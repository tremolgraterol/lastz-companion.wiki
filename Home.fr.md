<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/banner.jpeg" width="860" alt="lastz-companion">
</p>

# lastz-companion — Wiki (Français)

Votre copilote pour **Last Z: Survival Shooter** : bot de routines,
outils d'alliance et chatbot LLM local — par injection Lua dans le
processus du jeu. Sans clics, sans macros, sans OCR.

<sub>Projet de fan, non affilié — aucun asset du jeu.</sub>

🌐 [[Home.en|English]] · [[Home|Español]] · [[Home.pt|Português]] ·
[[Home.vi|Tiếng Việt]] · [[Home.tr|Türkçe]] · [[Home.id|Indonesia]] ·
[[Home.de|Deutsch]] · **Français** · [[Home.ru|Русский]] ·
[[Home.ko|한국어]] · [[Home.ja|]] · [[Home.zh-CN|]]

## Installation rapide (1 clic)

**Requis** : Windows 10/11 + client du jeu (Survival.exe) ouvert.

1. Télécharge le ZIP : bouton vert **Code → Download ZIP** sur le repo, extrais
2. **Double-clic** sur `install.bat` — installe Python tout seul s'il
   manque (`winget`), installe les dépendances, propose le démarrage auto
3. Jeu ouvert :

```bash
cd bot
python -u lastz_agent.py daily    # routine complète
python -u lastz_agent.py watch    # daemon autonome
```

## Fonctionnalités

| Commande | Description |
|----------|-------------|
| `daily` | Routine complète : dons tech, aide alliance, courrier, quêtes, VIP, passe, radar, ressources + carburant |
| `watch` | Daemon autonome jeu ouvert : aide les membres, collecte récompenses, soigne hôpital, ferme popups |
| Chatbot | Répond aux questions du jeu dans le chat d'alliance |
| News | Publie annonces + gift codes au panneau ~toutes les 8 min |
| Briefing VS | Rappel quotidien du VS Duel |
| `say`/`chat` | Lire et envoyer des messages au chat |

## Pages détaillées

Documentation approfondie en espagnol / anglais :

- [[Instalación]] · [[Comandos]] · [[FAQ]]
- [[Cómo funciona]] · [[API interna]] · [[El comando do]] · [[Chatbot]]
- [[Hospital]] · [[Observador de presencia]] · [[Ranking y baremo]] · [[Roadmap]]
- [README (Français)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.fr.md)

## Auteur

**[0mG]Tr3w0L** — R4 de l'alliance **OMEGA**, zone #789.

> ⚠️ Automatiser un jeu en ligne peut violer les Conditions
> d'utilisation — à vos risques.
