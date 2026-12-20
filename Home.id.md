<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/banner.jpeg" width="860" alt="lastz-companion">
</p>

# lastz-companion — Wiki (Bahasa Indonesia)

Copilot untuk **Last Z: Survival Shooter**: bot rutinitas, alat aliansi
dan chatbot LLM lokal — via injeksi Lua dalam proses game. Tanpa klik,
tanpa makro, tanpa OCR.

<sub>Proyek fan, tanpa afiliasi — tanpa aset game.</sub>

🌐 [[Home.en|English]] · [[Home|Español]] · [[Home.pt|Português]] ·
[[Home.vi|Tiếng Việt]] · [[Home.tr|Türkçe]] · **Indonesia** ·
[[Home.de|Deutsch]] · [[Home.fr|Français]] · [[Home.ru|Русский]] ·
[[Home.ko|한국어]] · [[Home.ja|]] · [[Home.zh-CN|]]

## Instalasi cepat (1 klik)

**Syarat**: Windows 10/11 + client game (Survival.exe) terbuka.

1. Unduh ZIP: tombol hijau **Code → Download ZIP** di repo, ekstrak
2. **Klik dua kali** `install.bat` — Python terinstal sendiri jika belum
   ada (`winget`), dependensi dipasang, ditawari autostart
3. Dengan game terbuka:

```bash
cd bot
python -u lastz_agent.py daily    # rutinitas lengkap
python -u lastz_agent.py watch    # daemon otonom
```

## Fitur

| Perintah | Deskripsi |
|----------|-----------|
| `daily` | Rutinitas lengkap: donasi tech, bantu aliansi, mail, quest, VIP, pass, radar, kumpulkan sumber daya + bahan bakar |
| `watch` | Daemon saat game terbuka: bantu anggota, klaim hadiah, sembuhkan RS, tutup popup |
| Chatbot | Menjawab pertanyaan game di chat aliansi |
| Berita | Posting pengumuman + gift code ke papan ~tiap 8 menit |
| Briefing VS | Pengingat harian VS Duel |
| `say`/`chat` | Baca dan kirim pesan chat |

## Halaman detail

Dokumentasi mendalam dalam Spanyol / Inggris:

- [[Instalación]] · [[Comandos]] · [[FAQ]]
- [[Cómo funciona]] · [[API interna]] · [[El comando do]] · [[Chatbot]]
- [[Hospital]] · [[Observador de presencia]] · [[Ranking y baremo]] · [[Roadmap]]
- [README (Indonesia)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.id.md)

## Pembuat

**[0mG]Tr3w0L** — R4 aliansi **OMEGA**, zona #789.

> ⚠️ Mengotomatisasi game online dapat melanggar Ketentuan Layanan —
> gunakan dengan risiko sendiri.
