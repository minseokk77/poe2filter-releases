# POE2 AutoFilter v1.8.4 릴리즈 노트

## 🔧 카카오 & 글로벌 계정 연동 안정화
- **카카오 로그인 서브도메인 간섭 차단**: 카카오 인증/로그인 서브도메인에서 발생하던 강제 리다이렉트 루프를 제거하고 `poe2.kakaogames.com` / `pathofexile2.com` 본 사이트에서만 안전하게 동작하도록 수정했습니다.
- **페이지 무관 즉시 캐릭터 추출**: 로그인 완료 직후 어느 페이지에 도착하든 `/character-window/get-characters?realm=poe2` 및 `/character-window/get-characters` JSON API를 우선 호출해 캐릭터 목록을 즉시 불러옵니다.
- **창 닫힘 시 멈춤 버그 해결**: 동기화 창을 수동으로 닫아도 `스크래핑 중...` 상태에 영구 고정되지 않고 즉시 정상 해제됩니다.
