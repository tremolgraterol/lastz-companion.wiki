<p align="center">
  <img src="https://raw.githubusercontent.com/wiki/tremolgraterol/lastz-companion/banner.jpeg" width="860" alt="lastz-companion">
</p>

# lastz-companion — Wiki (한국어)

**Last Z: Survival Shooter** 코파일럿: 루틴 봇, 연맹 도구, 로컬 LLM
챗봇 — 게임 프로세스 내 라이브 Lua 인젝션. 클릭 없음, 매크로 없음,
OCR 없음.

<sub>팬 프로젝트, 무제휴 — 게임 에셋 미사용.</sub>

🌐 [[Home.en|English]] · [[Home|Español]] · [[Home.pt|Português]] ·
[[Home.vi|Tiếng Việt]] · [[Home.tr|Türkçe]] · [[Home.id|Indonesia]] ·
[[Home.de|Deutsch]] · [[Home.fr|Français]] · [[Home.ru|Русский]] ·
**한국어** · [[Home.ja|]] · [[Home.zh-CN|]]

## 빠른 설치 (원클릭)

**필요**: Windows 10/11 + 실행 중인 게임 클라이언트 (Survival.exe).

1. ZIP 다운로드: 저장소의 초록색 **Code → Download ZIP**, 압축 해제
2. `install.bat` **더블클릭** — Python 없으면 자동 설치(`winget`),
   의존성 설치, 자동 시작 여부 질문
3. 게임 실행 상태에서:

```bash
cd bot
python -u lastz_agent.py daily    # 전체 루틴
python -u lastz_agent.py watch    # 자율 데몬
```

## 기능

| 명령어 | 설명 |
|--------|------|
| `daily` | 전체 루틴: 테크 기부, 연맹 지원, 우편, 퀘스트, VIP, 패스, 레이더, 자원 + 연료 수집 |
| `watch` | 게임 열린 동안 자율: 멤버 지원, 보상 수령, 병원 치료, 팝업 닫기 |
| 챗봇 | 연맹 채팅에서 게임 질문 답변 |
| 뉴스 | 공식 공지 + 기프트 코드 게시판에 ~8분마다 |
| VS 브리핑 | 매일 VS Duel 알림 |
| `say`/`chat` | 채팅 읽기 및 메시지 보내기 |

## 상세 페이지

심화 문서는 스페인어 / 영어로 유지:

- [[Instalación]] · [[Comandos]] · [[FAQ]]
- [[Cómo funciona]] · [[API interna]] · [[El comando do]] · [[Chatbot]]
- [[Hospital]] · [[Observador de presencia]] · [[Ranking y baremo]] · [[Roadmap]]
- [README (한국어)](https://github.com/tremolgraterol/lastz-companion/blob/main/README.ko.md)

## 제작자

**[0mG]Tr3w0L** — **OMEGA** 연맹 R4, zone #789.

> ⚠️ 온라인 게임 자동화는 이용약관 위반일 수 있습니다 —
> 본인 책임 하에 사용하세요.
