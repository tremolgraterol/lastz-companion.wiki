<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/banner.jpeg" width="860" alt="lastz-companion">
</p>

# lastz-companion — Wiki (Tiếng Việt)

Trợ lý cho **Last Z: Survival Shooter**: bot routine, công cụ liên minh và
chatbot LLM local — chạy bằng Lua injection trong tiến trình game. Không
click, không macro, không OCR.

<sub>Dự án fan-made, không liên kết — không dùng tài nguyên game.</sub>

🌐 [[Home.en|English]] · [[Home|Español]] · [[Home.pt|Português]] ·
**Tiếng Việt** · [[Home.tr|Türkçe]] · [[Home.id|Indonesia]] ·
[[Home.de|Deutsch]] · [[Home.fr|Français]] · [[Home.ru|Русский]] ·
[[Home.ko|한국어]] · [[Home.ja|]] · [[Home.zh-CN|]]

## Cài đặt nhanh (1 click)

**Yêu cầu**: Windows 10/11 + client game (Survival.exe) đang mở.

1. Tải ZIP: nút xanh **Code → Download ZIP** trên repo, giải nén
2. **Click đúp** `install.bat` — tự cài Python nếu thiếu (`winget`),
   cài dependencies, hỏi khởi động cùng Windows
3. Với game đang mở:

```bash
cd bot
python -u lastz_agent.py daily    # routine đầy đủ
python -u lastz_agent.py watch    # daemon tự động
```

**Lưu ý**: "Press any key" = chỉ là dừng màn hình — **bấm phím bất kỳ**
để tiếp tục, KHÔNG phải nhập key/mật khẩu!

## Chức năng

| Lệnh | Mô tả |
|------|-------|
| `daily` | Routine đầy đủ: donate, help liên minh, thư, nhiệm vụ, VIP, pass, radar, thu tài nguyên + nhiên liệu |
| `watch` | Daemon khi game mở: help thành viên, nhận thưởng, chữa hospital, đóng popup |
| Chatbot | Trả lời câu hỏi game trong chat liên minh |
| Tin tức | Đăng tin + gift code lên bảng ~8 phút/lần |
| Briefing VS | Nhắc VS Duel hằng ngày |
| `say`/`chat` | Đọc và gửi tin nhắn chat |

## Trang chi tiết

Tài liệu sâu bằng tiếng Tây Ban Nha / Anh:

- [[Instalación]] · [[Comandos]] · [[FAQ]]
- [[Cómo funciona]] · [[API interna]] · [[El comando do]] · [[Chatbot]]
- [[Hospital]] · [[Observador de presencia]] · [[Ranking y baremo]] · [[Roadmap]]
- [README (Tiếng Việt)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.vi.md)

## Tác giả

**[0mG]Tr3w0L** — R4 liên minh **OMEGA**, zone #789.

> ⚠️ Tự động hóa game online có thể vi phạm Điều khoản dịch vụ —
> tự chịu rủi ro.
