<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/banner.jpeg" width="860" alt="lastz-companion">
</p>

# lastz-companion — Wiki (Português)

Seu copiloto para **Last Z: Survival Shooter**: bot de rotinas, ferramentas
de aliança e chatbot com LLM local — via injeção Lua dentro do processo do
jogo. Sem cliques, sem macros, sem OCR.

<sub>Projeto de fãs, sem afiliação — sem assets do jogo.</sub>

🌐 [[Home.en|English]] · [[Home|Español]] · **Português** ·
[[Home.vi|Tiếng Việt]] · [[Home.tr|Türkçe]] · [[Home.id|Indonesia]] ·
[[Home.de|Deutsch]] · [[Home.fr|Français]] · [[Home.ru|Русский]] ·
[[Home.ko|한국어]] · [[Home.ja|]] · [[Home.zh-CN|]]

## Instalação rápida (1 clique)

**Requisitos**: Windows 10/11 + cliente do jogo (Survival.exe) aberto.

1. Baixe o ZIP: botão verde **Code → Download ZIP** no repo, extraia
2. **Duplo clique** em `install.bat` — instala Python sozinho se faltar
   (`winget`), instala dependências e oferece auto-arranque
3. Com o jogo aberto:

```bash
cd bot
python -u lastz_agent.py daily    # rotina completa
python -u lastz_agent.py watch    # daemon autônomo
```

## O que faz

| Recurso | Descrição |
|---------|-----------|
| `daily` | Rotina completa: doações, ajuda à aliança, correio, quests, VIP, passe, radar, coleta de recursos + combustível |
| `watch` | Daemon autônomo com o jogo aberto: ajuda membros, coleta recompensas, cura hospital, fecha popups |
| Chatbot | Responde perguntas do jogo no chat da aliança |
| Notícias | Publica novidades + gift codes no mural ~cada 8 min |
| Briefing VS | Lembrete diário do VS Duel no mural |
| `say`/`chat` | Ler e enviar mensagens no chat |

## Páginas detalhadas

Documentação profunda em espanhol / inglês:

- [[Instalación]] · [[Comandos]] · [[FAQ]]
- [[Cómo funciona]] · [[API interna]] · [[El comando do]] · [[Chatbot]]
- [[Hospital]] · [[Observador de presencia]] · [[Ranking y baremo]] · [[Roadmap]]
- [README (Português)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.pt.md)

## Autor

**[0mG]Tr3w0L** — R4 da **OMEGA**, zona #789.

> ⚠️ Automatizar um jogo online pode violar os Termos de Serviço —
> use por sua conta e risco.
