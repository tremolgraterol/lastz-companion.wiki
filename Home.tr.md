<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/banner.jpeg" width="860" alt="lastz-companion">
</p>

# lastz-companion — Wiki (Türkçe)

**Last Z: Survival Shooter** yardımcınız: rutin botu, ittifak araçları ve
yerel-LLM chatbot — oyun süreci içinde canlı Lua enjeksiyonuyla. Tıklama
yok, makro yok, OCR yok.

<sub>Hayran projesi, bağlantısız — oyun varlığı kullanılmaz.</sub>

🌐 [[Home.en|English]] · [[Home|Español]] · [[Home.pt|Português]] ·
[[Home.vi|Tiếng Việt]] · **Türkçe** · [[Home.id|Indonesia]] ·
[[Home.de|Deutsch]] · [[Home.fr|Français]] · [[Home.ru|Русский]] ·
[[Home.ko|한국어]] · [[Home.ja|]] · [[Home.zh-CN|]]

## Hızlı kurulum (tek tık)

**Gereken**: Windows 10/11 + açık oyun istemcisi (Survival.exe).

1. ZIP indir: repo sayfasında yeşil **Code → Download ZIP**, çıkar
2. `install.bat`'a **çift tıkla** — Python eksikse kendisi kurar
   (`winget`), bağımlılıkları yükler, autostart önerir
3. Oyun açıkken:

```bash
cd bot
python -u lastz_agent.py daily    # tam rutin
python -u lastz_agent.py watch    # otonom daemon
```

## Ne yapar

| Komut | Açıklama |
|-------|----------|
| `daily` | Tam rutin: tech bağışı, ittifak yardımı, posta, görevler, VIP, bilet, radar, kaynak + yakıt |
| `watch` | Oyun açıkken otonom: üyelere yardım, ödül toplar, hastane iyileştirir, popup kapatır |
| Chatbot | İttifak sohbetinde oyun sorularını yanıtlar |
| Haberler | Resmi duyuru + hediye kodunu panoya ~8 dk'da yazar |
| VS brifingi | Günlük VS Duel hatırlatması |
| `say`/`chat` | Sohbeti oku ve mesaj gönder |

## Detaylı sayfalar

Derin dokümantasyon İspanyolca / İngilizce:

- [[Instalación]] · [[Comandos]] · [[FAQ]]
- [[Cómo funciona]] · [[API interna]] · [[El comando do]] · [[Chatbot]]
- [[Hospital]] · [[Observador de presencia]] · [[Ranking y baremo]] · [[Roadmap]]
- [README (Türkçe)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.tr.md)

## Yazar

**[0mG]Tr3w0L** — **OMEGA** ittifakı R4, bölge #789.

> ⚠️ Çevrimiçi oyunu otomatikleştirmek Hizmet Şartlarını ihlal
> edebilir — riski sizindir.
