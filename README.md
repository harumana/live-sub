# Live Sub

브라우저에서 유튜브 등 탭 오디오를 잡아 일본어 음성을 실시간으로 한국어 자막으로 번역해 주는 단일 HTML 웹앱.

- 배포: https://harumana.github.io/live-sub/
- 사용: PC 크롬에서 열고 **설정** 탭에 Deepgram API 키를 입력한 뒤 **탭 소리 잡기** → 공유할 유튜브 탭 선택(탭 오디오 공유 켜기)
- 미니 창: `Document Picture-in-Picture` (PC 크롬)
- API 키는 브라우저 `localStorage`에만 저장되며 이 저장소에는 어떤 키·개인정보도 들어 있지 않음

## 구성

- `index.html` — 앱 전체 (STT: Deepgram WebSocket, 번역: Google GTX / Gemini 선택)
