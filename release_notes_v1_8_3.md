# POE2 AutoFilter v1.8.3 릴리즈 노트

## ⚡ 초고속 Cloudflare R2 CDN 업데이트 파이프라인 적용
- **업데이트 서버 전환**: 인앱 자동 업데이트가 Cloudflare R2 글로벌 CDN(`https://poe2dl.minseok.online`)을 최우선으로 조회하여 다운로드 속도와 안정성이 대폭 향상되었습니다.
- **이중화 안전장치**: R2 연결이 일시적으로 불가할 경우 기존 GitHub Releases 저장소로 자동 폴백됩니다.
- **디스코드 직접 다운로드 고속화**: 디스코드 다운로드 채널의 설치 파일 링크도 Cloudflare R2 CDN으로 전환되었습니다.
