<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/banner.jpeg" width="860" alt="lastz-companion">
</p>

# lastz-companion — Wiki

Tu copiloto para **Last Z: Survival Shooter**: bot de rutinas, panel de escritorio con reportes de alianza en SQLite y chatbot con LLM local. Todo por inyección Lua en vivo — sin clics, sin macros, sin OCR.

<sub>Proyecto de fans, sin afiliación — sin assets del juego.</sub>

🌐 [English](Home.en) · **Español** · [Português](Home.pt) · [Tiếng Việt](Home.vi) · [Türkçe](Home.tr) · [Indonesia](Home.id) · [Deutsch](Home.de) · [Français](Home.fr) · [Русский](Home.ru) · [한국어](Home.ko) · [日本語](Home.ja) · [简体中文](Home.zh-CN)

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/info.jpeg" width="760" alt="lastz-companion">
</p>

## Descarga rápida

- **Instalador Windows (recomendado, sin Python)**: descarga [`lastz-companion-setup.exe`](https://github.com/tremolgraterol/lastz-companion/releases/latest) (o el ZIP portable `lastz-companion.zip`). Binarios oficiales firmados con Authenticode y escaneados vía **SignPath**.
- **Idioma y ventana**: selector **`🌐 EN / ES / Auto`** en la cabecera del panel + pin opcional **`📌`** (ventana normal por defecto).
- **Seguro para F2P**: `donate_gold_cap` viene en **`0`** diamantes/día por defecto.
- **Reportes en chat para R4/R5**: escribe `!reporte`, `!top`, `!vs`, `!sinaporte`, `!bajas`, `!inactivos` o `!jugador <nombre>` directo en el chat del juego.

## Empezar

| Página | Qué encontrarás |
|--------|-----------------|
| [[Instalación]] | Instalador Windows `.exe`, `install.bat`, requisitos y solución de problemas |
| [[Comandos]] | Referencia completa de todos los comandos del CLI |
| [[FAQ]] | Preguntas frecuentes (SmartScreen, ToS, problemas comunes) |

## En profundidad

| Página | Qué encontrarás |
|--------|-----------------|
| [[Cómo funciona]] | Arquitectura modular y transporte Python ↔ Lua ↔ Frida |
| [[API interna]] | La superficie Lua verificada del juego (`game_api.md`) |
| [[El comando do]] | Lenguaje natural → Lua: cómo el LLM ejecuta tareas |
| [[Chatbot]] | Conocimiento (`game_knowledge.md`), RAG/filtros multilingües, briefing VS y comandos `!` R4/R5 |
| [[Hospital]] | Curación en lotes por eventos, ayudas y aceleradores opcionales |
| [[Observador de presencia]] | Quién se conecta y cuándo — mapa horario en SQLite |
| [[Ranking y baremo]] | Seguimiento general unificado (Score 0–100, filtros, semana ISO, CSV) + reportes `!` en chat |

## Para contribuir

- [[Roadmap]] — features pendientes y cómo proponer nuevas
- [[API interna]] — donde documentar lo que verifiques en vivo

## Enlaces

- [Repositorio en GitHub](https://github.com/tremolgraterol/lastz-companion)
- [Releases / Instaladores](https://github.com/tremolgraterol/lastz-companion/releases/latest)
- [Sitio de documentación (12 idiomas)](https://tremolgraterol.github.io/lastz-companion/)
- [README (EN)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.md) · [README (ES)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.es.md)

### Del juego

- [Sitio oficial de Last Z](https://last-z.com/#/es/home)
- [Guías de referencia (lastzguides.com)](https://lastzguides.com)
- [StressWar Planner (investigación, edificios y simuladores)](https://lastz.stresswar.com)

## Autor

<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/perfil.png" width="160" alt="Tr3w0L — OMEGA">
</p>

**[0mG]Tr3w0L** — R4 de **OMEGA**, zona de batalla #789.

> ⚠️ Automatizar un juego online puede violar sus Términos de Servicio.
> Este proyecto busca **reducir clics repetitivos y ayudar a los oficiales a gestionar su alianza** — úsalo bajo tu responsabilidad.
