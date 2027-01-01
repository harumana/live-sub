# Live Sub

브라우저에서 유튜브 등 탭 오디오를 잡아 일본어 음성을 실시간으로 한국어 자막으로 번역해 주는 단일 HTML 웹앱.

- 배포: https://harumana.github.io/live-sub/
- 진입 주소 하나: https://harumana.github.io/live-sub/ (기본 방 `jjoo-82941`)
- **보기** — 위쪽 유튜브 영상 + 아래쪽 실시간 자막, `자막만 크게` 토글
- **송출** — 유튜브 링크·인라인 플레이어·탭 소리 잡기·Deepgram 키·용어집·자막 미리보기
- 기존 주소 호환: `?view=jjoo-82941` → 보기, `?send=jjoo-82941` → 송출, `player.html?room=jjoo-82941` → 송출
- 사용: PC 크롬에서 **송출** 탭에 Deepgram API 키를 넣고 유튜브 링크를 튼 뒤 **탭 소리 잡기** → 공유할 탭 선택(탭 오디오 공유 켜기)
- 미니 창: `Document Picture-in-Picture` (PC 크롬)
- API 키는 브라우저 `localStorage`에만 저장되며 이 저장소에는 어떤 키·개인정보도 들어 있지 않음
