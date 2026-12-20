<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/banner.jpeg" width="860" alt="lastz-companion">
</p>

# lastz-companion — Wiki (Русский)

Ваш помощник для **Last Z: Survival Shooter**: бот рутин, инструменты
альянса и чатбот с локальной LLM — через Lua-инъекцию в процессе игры.
Без кликов, без макросов, без OCR.

<sub>Фан-проект, не аффилирован — ресурсы игры не используются.</sub>

🌐 [[Home.en|English]] · [[Home|Español]] · [[Home.pt|Português]] ·
[[Home.vi|Tiếng Việt]] · [[Home.tr|Türkçe]] · [[Home.id|Indonesia]] ·
[[Home.de|Deutsch]] · [[Home.fr|Français]] · **Русский** ·
[[Home.ko|한국어]] · [[Home.ja|]] · [[Home.zh-CN|]]

## Быстрая установка (1 клик)

**Требуется**: Windows 10/11 + открытый клиент игры (Survival.exe).

1. Скачай ZIP: зелёная **Code → Download ZIP** в репозитории, распакуй
2. **Двойной клик** по `install.bat` — Python установится сам (`winget`),
   зависимости поставятся, предложит автозапуск
3. С открытой игрой:

```bash
cd bot
python -u lastz_agent.py daily    # полная рутина
python -u lastz_agent.py watch    # автономный демон
```

## Возможности

| Команда | Описание |
|---------|----------|
| `daily` | Полная рутина: донаты, помощь альянсу, почта, задания, VIP, пропуск, радар, ресурсы + топливо |
| `watch` | Демон пока игра открыта: помогает участникам, собирает награды, лечит госпиталь, закрывает попапы |
| Чатбот | Отвечает на вопросы по игре в чате альянса |
| Новости | Публикует анонсы + гифт-коды на доске ~каждые 8 мин |
| VS-брифинг | Ежедневное напоминание VS Duel |
| `say`/`chat` | Читать и отправлять сообщения чата |

## Подробные страницы

Глубокая документация на испанском / английском:

- [[Instalación]] · [[Comandos]] · [[FAQ]]
- [[Cómo funciona]] · [[API interna]] · [[El comando do]] · [[Chatbot]]
- [[Hospital]] · [[Observador de presencia]] · [[Ranking y baremo]] · [[Roadmap]]
- [README (Русский)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.ru.md)

## Автор

**[0mG]Tr3w0L** — R4 альянса **OMEGA**, зона #789.

> ⚠️ Автоматизация онлайн-игры может нарушать Условия обслуживания —
> используйте на свой риск.
